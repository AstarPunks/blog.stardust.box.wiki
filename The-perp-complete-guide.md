# perp攻略大全

「perp（パープ）」は、perpetual contract（無期限契約） の略で、暗号資産（仮想通貨）の無期限先物取引を指します。

 * https://www.apex.exchange/blog/detail/Perpetuals-Trading-Strategies-Playbook

# perp向けインジケーター

<img width="981" height="55" alt="image" src="https://github.com/user-attachments/assets/1146a29a-f056-4804-8ed9-ec4b12bba569" />

## Funding Rate（資金調達率）

<img width="155" height="47" alt="image" src="https://github.com/user-attachments/assets/bdfea4e6-d2dc-4984-824d-e0821db0655a" />

<img width="136" height="63" alt="image" src="https://github.com/user-attachments/assets/013b90f6-d964-480b-97f6-8f4b78f78444" />

資金調達手数料は、ロングとショートのポジション保有者間で1時間ごとに交換されます。資金調達率は、1時間ごとにリアルタイムで変動することに注意してください。決済時に資金調達率がプラスの場合、ロングポジション保有者はショートポジション保有者に支払います。資金調達率がマイナスの場合、ショートポジション保有者はロングポジション保有者に支払います。資金調達手数料は、決済時のポジション価値を使用して計算されます。

 * 資金調達手数料=ポジションサイズ*インデックス価格*資金調達率
 * perp特有の重要指標。
 * ロング（買い）が多いとプラス、ショート（売り）が多いとマイナスになります。
 * 過熱状態（極端に高い/低いFunding）は逆張りサインとして有効。

### Funding Rate 戦略の黄金ルール

| 状況 | 狙う方向 | 理由 |
|------|------------|------|
| Funding が極端にプラス | ショート狙い | ロング過熱・逆張り有効 |
| Funding が極端にマイナス | ロング狙い | 売り過熱・反発期待 |
| Funding が中立 | トレンドフォロー | 偏りなく素直な値動き | 

### Funding Rate の実践的な読み方

| Funding Rate | 市場の状態 | トレーダー心理 | 相場の傾向 | 戦略のヒント |
|---------------|-------------|------------------|--------------|----------------|
| **+0.01% 以下** | 落ち着いた相場 | 買い・売りのバランスが良い | 中立〜穏やかな上昇 | 素直にトレンドフォローでOK |
| **+0.02〜+0.05%** | 強気がやや優勢 | ロングポジションが増加 | 短期的に上昇しやすいが過熱注意 | ロング短期利確・逆張り準備 |
| **+0.06%以上** | 過熱気味の強気相場 | 多くの人がロングに偏る | 上ヒゲや急落に注意（ロング狩りリスク） | ショート検討（Funding逆張り） |
| **−0.01〜−0.05%** | 弱気がやや優勢 | ショートポジションが増加 | 下落傾向 | 短期ショート有効だが注意 |
| **−0.06%以下** | 過熱した弱気相場 | 皆が売っている | 売られすぎ → 反発リスク | ロング検討（Funding逆張り） |


## Open Interest（未決済建玉）

<img width="144" height="58" alt="image" src="https://github.com/user-attachments/assets/bdecf0d8-2e94-4d68-8613-4d557e4d77ff" />

<img width="148" height="53" alt="image" src="https://github.com/user-attachments/assets/6be4f1c8-5be1-4c25-8edc-0868b662b8c1" />

 * 市場にどれだけポジションが積み上がっているかを示す。ロングとショートポジションの合計です。
 * 価格上昇＋OI上昇 → 新規ロング流入
 * 価格上昇＋OI減少 → ショートの損切り（ショートカバー）
 * 価格とOIの乖離を見ると、トレンドの強弱がわかります。

## MACD（Moving Average Convergence Divergence：移動平均収束拡散法）

<img width="1124" height="218" alt="image" src="https://github.com/user-attachments/assets/88163f65-8d32-4ea6-844a-a8445f1da641" />

MACDは「トレンドの方向」と「勢い（モメンタム）」を可視化するインジケーターです。
短期と長期の移動平均線の差を利用しており、トレンドの転換点 や 勢いの変化 を捉えるのに優れています。

### 構成要素

 * MACDライン（青線）：短期EMA（例：12期間）− 長期EMA（例：26期間）
 * シグナルライン（オレンジ線）：MACDラインの9期間平均
 * ヒストグラム（棒グラフ）：MACDライン − シグナルライン

## 見方（Perp取引での使い方）

 * MACDラインがシグナルラインを上抜け → 上昇トレンドの始まり（買いサイン）
 * MACDラインがシグナルラインを下抜け → 下落トレンドの始まり（売りサイン）
 * ヒストグラムが0ライン付近から反転 → モメンタム転換の初動
 * 急激な拡大 → 過熱気味、利確ポイントの目安にもなる
 * MACDをFunding Rateと組み合わせると、「ロング/ショートの偏り＋勢い」を判断しやすいです。

# RSI（Relative Strength Index：相対力指数）

<img width="1135" height="219" alt="image" src="https://github.com/user-attachments/assets/0daf08be-2eb3-4399-9149-663aeb51d0e3" />


RSIは、買われすぎ・売られすぎ を数値化したオシレーター系インジケーターです。
価格が上がり続けると数値が上昇し、下がり続けると低下します。
範囲は 0〜100。

## 基本の見方

 * 70以上 → 買われすぎ（反落の可能性）
 * 30以下 → 売られすぎ（反発の可能性）
 * 50付近 → 中立（トレンド方向を見極めるライン）

## 応用（Perpでの見方）

 * RSIが30以下→Fundingがプラス→ロング有利の逆張りチャンス
 * RSIが70以上→Fundingがマイナス→ショート過多の反発注意
 * ダイバージェンス（価格とRSIの方向が逆）→ トレンド転換の兆し
 * RSIは単独よりもMACDと組み合わせて確認すると信頼度が上がります。

## 出来高（Volume）

<img width="1115" height="105" alt="image" src="https://github.com/user-attachments/assets/2d7f76d8-bf7e-4313-9d96-bba9dedea88c" />


出来高は、その時間足でどれだけの取引が行われたか を示します。
市場参加者の活発さ・勢いを直接示すため、トレンドの信頼性を判断するのに非常に重要です。

 * 価格上昇＋出来高増 → 強い上昇トレンド（本物）
 * 価格上昇＋出来高減 → 上値の勢いが弱い（だましの可能性）
 * 価格下落＋出来高増 → パニック売り／強い下落トレンド
 * 出来高が急増 → トレンド転換やニュースの直後 であることが多い
 * 出来高が急増するタイミングでOI（建玉）も増えていれば、新しいポジションが積まれている＝トレンド継続 のサインです。

### 緑のバー

 * その時間足の終値が始値より高い（＝上昇）。
 * つまり「買いの勢いが強かった」ことを意味します。
 * 多くのトレーダーがロング方向に動いた、もしくはショートの買い戻しが発生したタイミング。

### 赤のバー

 * その時間足の終値が始値より低い（＝下落）。
 * 売りの勢いが強かった」ことを示します。
 * ロング勢が利確・損切りしている、またはショートが積み上がっているタイミング。


# 短期perp向けの手法

| 目的 | 推奨インジケータ構成 |
|------|--------------------|
| スキャルピング（1〜5分足） | VWAP + EMA20 + Funding Rate |
| デイトレード（15〜60分足） | MACD + RSI + EMA50 + OI |
| スイング（4H〜1D） | Bollinger + EMA200 + Volume + Funding |


# プラットフォームの選定

## HyperLiquid

 * 指値の際のコストが0なので短期トレードに向いている
 * https://hyperfoundation.org/
 * https://hyperliquid.gitbook.io/hyperliquid-docs

## Apex Protocol

 * zklinkによる複数のチェーンの流動性を束ねているので、成行買いすると必ず成功する
 * https://www.apex.exchange/
 * https://apex-pro.gitbook.io/apex-pro/


# 便利なTool

 * https://debank.com/
 * https://coinmarketcap.com/ja/

# BGM

 * https://www.youtube.com/watch?v=UP4sVlzoO_I


