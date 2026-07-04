# Vercel デプロイ可否 調査結果

> 「Vercel がサーバー側にも対応した」という 2026 年のニュースを踏まえ、
> FuzeFur（Next.js 16 + Colyseus + Phaser の1プロセス同居構成）を
> Vercel にデプロイできるかを実機仕様ベースで再検証した結果。
> 作成: 2026-07-04 ／ 前提資料: `docs/deployment-plan.md`

## 結論（TL;DR）

**現状の構成のままでは Vercel にデプロイできない。ニュースは事実だが、この問題は解決しない。**

- ✅ ニュースは本物: **Vercel が WebSocket をネイティブ対応**（2026-06-22 Public Beta / Fluid Compute 上で動作）。
- ❌ しかし本プロジェクトの 2 つの根本ブロッカーは解消されない:
  1. **Vercel は Next.js の「カスタムサーバー(`server.ts`)」を実行しない。** 本構成の心臓部が動かない。
  2. **Colyseus はメモリ上に権威ルーム状態を持つ常駐プロセス前提。** Vercel の関数は短命・800秒上限・接続の再ピン留め不保証で、この前提と本質的に噛み合わない。
- ✅ **「Vercel を使う」現実解はある**: **フロント（Next.js）だけ Vercel、ゲームサーバー（Colyseus）は Fly.io / Railway** に分離するハイブリッド構成。コードは既に `NEXT_PUBLIC_SERVER_URL` で対応済み。
- 👉 **推奨: `docs/deployment-plan.md` の通り Fly.io に一括デプロイ**（最安・無改変・運用ゼロ）。Vercel を強く使いたい場合のみハイブリッドを検討。

## ニュースの正体（何が新しくなったか）

| 項目 | 内容 |
|---|---|
| 発表 | **2026-06-22 「WebSocket support is now in Public Beta」** |
| 基盤 | **Fluid Compute** 上で動作（1インスタンスが複数呼び出し／複数WS接続を共有） |
| 使い方 | 標準 Node.js の WS ライブラリ・Socket.IO・Nitro/Nuxt などが追加設定なしで動く |
| 課金 | Active CPU 課金（メッセージ処理中のCPU時間のみ課金、アイドル接続は課金対象外） |

これは「チャット・AIストリーミング・共同編集」など**外部ストアに状態を逃がせるリアルタイム用途**を想定した対応であり、Vercel が「伝統的な常駐サーバー」になったわけではない。

## なぜ本プロジェクトはこれでも不可なのか

### ブロッカー 1: カスタムサーバーが動かない（アーキテクチャ非対応）

本構成は `apps/web/server.ts` で **1つの HTTP サーバーに Next + Colyseus + Express(timesync/monitor) を同居**させている（README 参照）。
Vercel は Next.js を**サーバーレス関数として**動かすプラットフォームで、`next start` を伴うカスタムサーバーは**そもそも実行対象外**。WebSocket 対応が入っても、この起動方式自体が非対応なので土台から乗らない。

### ブロッカー 2: Colyseus の状態モデルが Vercel と本質的に不一致

Vercel の WebSocket は公式ドキュメントで以下を明言している:

| Vercel WS の仕様 | Colyseus への影響 |
|---|---|
| **接続は関数の最大実行時間で強制切断**（Pro/Ent でも上限 **800秒 ≒ 13分**） | 13分超の対戦・ロビー滞在で**全接続が切断**。ルーム＝プロセスなので状態も消滅 |
| **新規接続が同一インスタンスに届く保証なし**（再接続で別インスタンスに乗る） | 同じルームに入る2人が**別プロセスに着地**しうる。マッチメイキングが成立しない |
| **「rooms・presence・カウンタ等の状態はメモリに置かず外部ストア(Redis)へ」と明記** | Colyseus のインメモリ権威ルームは、この推奨事項と真っ向から反する |

Colyseus 0.14 は既定で **LocalPresence（インメモリ）** かつ**単一プロセスがルームの権威**。`deployment-plan.md` が指摘する通り、複数化には Redis Presence + Redis Driver が要るが、それでも「**ルームプロセスが長時間常駐し、そのルームの全プレイヤーを確実に同一プロセスへ集約する**」という前提は Vercel の短命・非ピン留め・800秒上限の関数では満たせない。

> 参考: 60fps 物理演算（matter-js）を回すサーバー権威型ゲームループを、CPU課金・短命関数で回すのはコスト・レイテンシ両面でも不利。

## 「Vercel を使いたい」場合の現実解: ハイブリッド構成

コードは既にこの分離に対応している（`apps/web/src/game/services/Network.ts` / `config.ts`）:

```ts
// NEXT_PUBLIC_SERVER_URL があればそれを、無ければ同一オリジンに接続する
const endpoint = Config.SERVER_URL?.length > 0
  ? Config.SERVER_URL
  : `${protocol}//${window.location.host}`;
```

| 層 | デプロイ先 | 役割 |
|---|---|---|
| フロント（Next.js/静的アセット/Phaser） | **Vercel** | CDN配信・プレビュー・自動HTTPS |
| ゲームサーバー（Colyseus/timesync/monitor） | **Fly.io or Railway**（常駐） | WS・インメモリ権威ルーム |

- 手順の要点: Colyseus を常駐ホストにデプロイ →（例）`wss://game.fuzefur.app` を発行 → Vercel 側の環境変数に `NEXT_PUBLIC_SERVER_URL=wss://game.fuzefur.app` を設定。
- 注意点:
  - **CORS / オリジン許可**を Colyseus 側で設定（現在は同一オリジン前提）。
  - `server.ts` は現状 Next も内包するため、**ゲームサーバー用に Next 同居を外した起動経路**が必要（＝多少の改修）。
  - 結局**常駐ホストは別途必要**（Vercel だけでは完結しない）。「デプロイ先が2つに増える」トレードオフを受け入れる構成。

## 最終評価

| 選択肢 | Vercel活用度 | 追加コスト/手間 | 判定 |
|---|---|---|---|
| **Vercel に一括デプロイ** | — | — | ❌ **不可**（カスタムサーバー非対応＋Colyseus状態モデル不一致） |
| **ハイブリッド**（フロント Vercel＋ゲーム Fly/Railway） | 部分的 | 常駐ホスト併用＋起動経路の改修＋CORS | △ 可能だが構成が二重化。Vercel に強い理由がある時のみ |
| **Fly.io に一括**（`deployment-plan.md`） | なし | 最小（Docker無改変） | ✅ **推奨**（最安 ≈$3-4/月・運用ゼロ・設計適合） |

**総括**: 「Vercel のサーバー対応」ニュースは正しく、汎用リアルタイム用途では大きな前進。しかし FuzeFur の
**カスタムサーバー＋Colyseus インメモリ権威**という設計とは相性が根本的に悪く、単体 Vercel デプロイは不可。
Vercel を使うなら「フロントだけ」に留めるハイブリッドが唯一の道で、それでも常駐ゲームサーバーは別に要る。
**MVP は当初計画通り Fly.io（次点 Railway）へ**の結論を維持するのが妥当。

## 出典

- [WebSocket support is now in Public Beta — Vercel Changelog](https://vercel.com/changelog/websocket-support-is-now-in-public-beta)
- [WebSockets — Vercel Docs](https://vercel.com/docs/functions/websockets)
- [Fluid compute — Vercel Docs](https://vercel.com/docs/fluid-compute)
- [Configuring Maximum Duration for Vercel Functions](https://vercel.com/docs/functions/configuring-functions/duration)
- [Does vercel support websockets now that we have fluid compute? — Vercel Community](https://community.vercel.com/t/does-vercel-support-websockets-now-that-we-have-fluid-compute/27205)
- [WebSockets on Vercel: why serverless functions can't host them — Ably](https://ably.com/topic/ai-stack/websockets-on-vercel-why-serverless-functions-cant-host-them)
