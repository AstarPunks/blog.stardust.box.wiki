# perp攻略大全

「perp（パープ）」は、perpetual contract（無期限契約） の略で、暗号資産（仮想通貨）の無期限先物取引を指します。

 * https://www.apex.exchange/blog/detail/Perpetuals-Trading-Strategies-Playbook

perpはspotなどと違い、実際のtokenと紐づかず、トレーダーのポジション(ロング or ショート)から損益が生まれるゼロサムゲームです。
perpは資金調達率という発明によって、2020年ごろに生まれました。

 * https://www.apex.exchange/blog/detail/perpetual-futures-trading-funding-rate

これによって、株のトレードなどで用いられていたデイトレやスイングの手法が適用しづらくなっています。

# プラットフォームの選定

## HyperLiquid

 * コストが安い
 * https://hyperfoundation.org/
 * https://hyperliquid.gitbook.io/hyperliquid-docs

<img width="352" height="38" alt="image" src="https://github.com/user-attachments/assets/be45df08-713e-43ef-89c2-6061461222cc" />


## Apex Protocol

 * zklinkによる複数のチェーンの流動性を束ねているので、成行買いすると必ず成功する
 * https://www.apex.exchange/
 * https://apex-pro.gitbook.io/apex-pro/

<img width="329" height="37" alt="image" src="https://github.com/user-attachments/assets/d26139fd-7f03-4582-b098-8e22fdc8da57" />


# 便利なTool

 * https://debank.com/
 * https://coinmarketcap.com/ja/

# BGM

 * https://www.youtube.com/watch?v=UP4sVlzoO_I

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

### Perp取引での見方

| 状況 | 読み方 |
|------|--------|
| 🟩 緑バー＋出来高急増 | 買いの勢いが強まりトレンド上昇中（ロング優勢） |
| 🟥 赤バー＋出来高急増 | 強い売り圧力（ショート優勢または利確ラッシュ） |
| 🟥🟩 赤緑交互＋出来高減少 | 相場が一時的に静まり、方向感のないレンジ相場 |


## VWAP（Volume Weighted Average Price：出来高加重平均価格）

<img width="1147" height="388" alt="image" src="https://github.com/user-attachments/assets/6100a321-7fb0-4753-90ea-b422d5228138" />

VWAPは、出来高を考慮した平均取引価格 です。
単なる平均ではなく「取引が多く行われた価格帯」を重視して算出されます。
機関投資家やプロトレーダーが「今日の平均的な取引コスト」を判断するために使用します。

 * 価格 > VWAP → 平均より上の価格で取引されている（＝買い優勢）
 * 価格 < VWAP → 平均より下の価格で取引されている（＝売り優勢）

### Perp取引での見方

| 状況 | 読み方 |
|------|--------|
| 価格がVWAPを上抜け | 上昇トレンド入りの可能性、ロング検討ゾーン |
| 価格がVWAPを下抜け | 下落トレンド入りの可能性、ショート検討ゾーン |
| VWAP付近で横ばい | 相場のバランスライン（レンジ状態） |

## Bollinger Bands（ボリンジャーバンド）

<img width="1142" height="380" alt="image" src="https://github.com/user-attachments/assets/7b1d0335-5e7e-4a0d-83d6-7a05e8fe6fbc" />

ボリンジャーバンドは、価格の平均値（通常はSMA）からの**標準偏差（σ）**をもとに作られる「価格のゆらぎ幅（ボラティリティ）」を示す指標です。
バンドの「広がり＝相場の活発さ」、「収縮＝停滞」を意味します。

 * 中央線：SMA（単純移動平均線）
 * 上限バンド：SMA + 2σ
 * 下限バンド：SMA - 2σ
 * 価格が上限バンドにタッチ → 過熱（買われすぎ）傾向
 * 価格が下限バンドにタッチ → 売られすぎ傾向
 * バンドが収縮（スクイーズ） → 近く大きな値動きが起きるサイン
 * バンドが拡大（エクスパンション） → トレンドが強く発生中

### Perp取引での見方

| 状況 | 読み方 |
|------|--------|
| 上限バンド＋出来高増 | トレンド強化の上昇相場（買い継続） |
| 下限バンド＋出来高増 | 下落トレンド強化（売り継続） |
| バンド収縮 | 近くブレイクアウトの可能性あり |

## EMA（Exponential Moving Average：指数平滑移動平均線）

<img width="1146" height="386" alt="image" src="https://github.com/user-attachments/assets/01bc05c6-7b99-4a07-8914-93fd8c5fd91b" />

EMAは、最新の価格により大きな重みを置く移動平均線。
SMAよりもトレンドの変化に反応が早く、スキャルピングや短期トレードで重宝されます。

 * 短期EMAが長期EMAを上抜け → ゴールデンクロス（上昇サイン）
 * 短期EMAが長期EMAを下抜け → デッドクロス（下落サイン）
 * 価格がEMAの上で推移 → 上昇トレンド中
 * 価格がEMAの下で推移 → 下落トレンド中

# 短期perp向けの手法

| 目的 | 推奨インジケータ構成 |
|------|--------------------|
| スキャルピング（1〜5分足） | VWAP + EMA20 + Funding Rate |
| デイトレード（15〜60分足） | MACD + RSI + EMA50 + OI |
| スイング（4H〜1D） | Bollinger + EMA200 + Volume + Funding |

# スキャルピングテンプレート

 * 板の厚さと気配値を見ながら数ティック抜きを狙う。
 * 指値で入り、すぐ約定しなければキャンセル。
 * 再度、板の位置を見て指値を再設定。
 * Post Onlyを使い、常にmaker手数料を狙う。

## 戦略ロジック（概念）

1. 板情報を確認（bid/askの厚み・スプレッド）
2. 流れの方向を判断（直近のprice momentum）
3. 有利な価格でPost Only指値注文を出す
4. 一定時間で約定しなければキャンセル
5. 板の位置に合わせて再度指値
6. 利確は＋0.1〜0.3%、損切りは−0.05〜0.1%で即撤退

## 実装テンプレート（擬似コード）

```python
# Hyperliquid スキャルピング テンプレート (擬似コード)

PAIR = "BTC-PERP"
LEVERAGE = 10
ORDER_SIZE = 0.02  # BTCなど少額
TAKE_PROFIT = 0.001  # +0.1%
STOP_LOSS = 0.0005   # -0.05%
TIMEOUT = 2          # 2秒以内に約定しなければキャンセル

def scalp():
    price = get_orderbook_mid(PAIR)
    direction = detect_trend(PAIR)  # 簡易トレンド判定

    if direction == "long":
        order_price = price * (1 - 0.0001)  # 少し下で指値買い
        place_limit_order(PAIR, "buy", order_price, ORDER_SIZE, post_only=True)
    else:
        order_price = price * (1 + 0.0001)  # 少し上で指値売り
        place_limit_order(PAIR, "sell", order_price, ORDER_SIZE, post_only=True)

    sleep(TIMEOUT)
    if not is_order_filled():
        cancel_order(PAIR)

    manage_positions(PAIR, TAKE_PROFIT, STOP_LOSS)
```

## ⚙️ 実際の操作ポイント（手動派向け）

| 手順 | 操作内容 | ポイント |
|------|-----------|----------|
| ① | 板を開いて買い・売りの厚さを観察 | スプレッドが狭いほどスキャ向き |
| ② | Post OnlyをON | テイカー手数料を避ける |
| ③ | 板の中で一段下／上に指値を置く | 流動性を奪わずに待機 |
| ④ | 約定しなければ即キャンセル | 板の動きに追従 |
| ⑤ | 約定後は即リミット注文を置く | +0.1〜0.3%利確、−0.1%損切り目安 |

## 上級者Tips

 * 反射神経より、ルール固定が重要。
 * 「1回で抜く幅・撤退幅・時間」を機械的に固定するとブレが減ります。
 * 取引ログを残す（HyperliquidのAPIで自動化可能）
 * 勝率よりも「平均損益比」を重視。

## 目安（BTC-PERPの場合）

| 板スプレッド | 取引難易度 | 推奨レバ | 利確幅 |
|---------------|-------------|-----------|---------|
| 0.5〜1ドル | 🌱 初心者向け | 5〜10x | 0.1% |
| 2〜5ドル | ⚙️ 中級 | 10〜20x | 0.2% |
| 10ドル以上 | ⚡ 高速反応必要 | 20〜50x | 0.3% |

## スキャルピングの指値注文

<img width="366" height="669" alt="image" src="https://github.com/user-attachments/assets/6e908882-f7ff-4891-a324-90a5a7e6c761" />

 * TIFは基本ALOで刺さらないとにIOCに切り替える

<img width="109" height="118" alt="image" src="https://github.com/user-attachments/assets/dbce404c-c69d-48ae-9652-ee68f14b83e9" />

# 参考文献

 * https://web.archive.org/web/20060801000000*/http://blog.livedoor.jp/tesuta1
 * https://qiita.com/tikeda123/items/3f4dd42c8f57333deeaf
