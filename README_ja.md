# ETH Hydra Gateway

**ETH Hydra Gateway** は、複数の Ethereum RPC を束ね、  
最も安定した応答を返すための「多首（Hydra）型ゲートウェイ」です。

Ethereum RPC は、混雑・レートリミット・一時的な停止・CORS 制限などによって  
しばしば不安定になります。  
ETH Hydra Gateway は、これらの問題を吸収し、  
フロントエンドから見て **常に安定した 1 つの RPC エンドポイント** を提供します。

---

## 特徴（日本語）

### 🐍 マルチ RPC フェイルオーバー
複数の Ethereum RPC（Infura / Alchemy / Cloudflare RPC など）を  
優先順に呼び出し、最初に成功したレスポンスを返します。

### 🌐 CORS フル対応
CORS ヘッダを自動的に付与し、  
**ブラウザから直接アクセスできる RPC** として利用可能です。

### 🔒 フロントエンドに API キーを晒さない
API キーはゲートウェイ側に配置するため、  
フロントエンドからは安全に利用できます。

### ⚡ 送金（eth_sendRawTransaction）の安定化
複数 RPC への送信により、  
一時的な RPC の停止による送金失敗を大幅に軽減します。

### 🌀 Dungeonize に最適化
Dungeonize のコンセプト「迷宮」「複数ルート」「最適経路探索」を象徴する  
“Hydra（多首の守護者）” をモデルにしたゲートウェイです。

---

## Use Cases（日本語）

- ブラウザウォレット（Burner / Temporary Wallet）
- スマートコントラクトの読み取り
- ETH や ERC20 の送金安定化
- CORS 問題の回避
- Rate Limit / Timeout の吸収
- Dungeonize での非中央集権型決済システム

---
