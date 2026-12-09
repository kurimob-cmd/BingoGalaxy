# BINGO GALAXY 🌌

セガのメダルゲーム「BINGO GALAXY」（2007年稼働）の公開ルール資料をもとにした、ファンメイドのブラウザ再現版です。単一HTMLで動作し、ビルド工程はありません。

## Play

https://kurimob-cmd.github.io/BingoGalaxy/

## Implemented systems

- **BET phase**: 10枚から開始し、初期オッズは20。BET +1 / +10ごとに「オッズ上昇・FEATURE獲得・上位化・変化なし」を抽選。オッズ進行度と未獲得FEATURE数に応じて抽選比率が変わるトレードオフモデル。BET上限500枚。練習用クレジットは+100で補充。
- **Odds**: 3スポット配当をオッズそのものとして計算。10〜300、色帯（青・緑・黄・赤・紫）を表示。4スポット×3、5スポット×8、オッズ300の5スポットは3,000枚。
- **5-ball draw**: 1〜3球目は緑、4球目は黄/緑、5球目は赤/緑。RETURN時は色・番号を再抽選。外周・中周・内周の重み付き抽選。
- **Bingo lines**: 縦5・横5・斜め2の12ラインで3/4/5連続を判定。複数ラインは合算し、同一ライン内は最大連続数で精算。SLASH BINGO / FULL SLASH BINGOの追加ラインにも対応。
- **Super lines**: 毎ゲーム12ラインから2本を抽選して2倍。SUPER LINEで追加2本、HYPER LINEで計4本を3倍（GREEN条件成立時）。
- **Features (18 types)**: 4-DIAMOND / 5-SPOTS、SLASH BINGO / FULL SLASH BINGO、4 CORNER / HI-RATE 4 CORNER、BONUS FREE / BONUS CENTER、SUPER LINE / HYPER LINE、ODDS UP / SUPER ODDS UP、W-NUMBERS / T-NUMBERS、RED SIDE / RED LENGTH / RED CROSS / RED X。BETごとに獲得・上位化し、成立条件が失われたFEATUREは「×」表示。
- **Feature conditions**: GREEN系は最初の3球がすべて5の倍数以外、YELLOW系は4球目が黄色かつ5の倍数、RED系は5球目が赤かつ5の倍数。
- **Zone control**: 通常 / 4-DIAMOND / 5-SPOTSの4ゾーン。3球確定後、4球目投入前に10秒間A〜Dを回転操作。カード上のリーチ待ち数字も表示。
- **Roulette chance**: 通常ゲームのBET締切後に低確率で発生。SUPER / HYPERの配当テーブルを反映。
- **Bonus card**: メインカードで新たにビンゴを成立させた3〜5球目の番号を蓄積。縦・横・斜めの5並びで次ゲーム無料のBONUS GAMEへ。複数ライン同時成立分は連続ボーナスとして保持し、2回目以降をSUPER STAGEにする。ボーナス中の再成立もSUPER STAGEへ継続。
- **BONUS GAME / COLOR BONUS**: 基本・SUPER STAGEのFEATURE構成、GREEN→YELLOW→REDの継続判定、段階配当を実装。ボーナス中の追加BETはCOLOR BONUS側のみを増額。
- **RIDE GAME**: 条件を満たした通常ゲームの獲得メダルを全BET（初期上限1,000枚）。追加FEATUREなし。3スポット倍率1.5 / 2 / 3 / 5、4スポット×3、5スポット×8。
- **RIDE JACKPOT**: 上下左右中央4スポットでBET×50。BET600枚以下の場合は中心も含む5スポットでSUPER JACKPOT 30,000枚。BETが600枚を超える場合はSUPER JACKPOT表示を消し、BET×50を適用。
- **History**: 現在のゲームを含む直近4ゲームの抽選結果と獲得枚数を表示。

## Controls

1. BETを決めて「START GAME」。
2. 抽選前にBET +1 / +10でオッズ・FEATUREを育てる。
3. 「LOCK BET & DRAW」で抽選開始。
4. 3球確定後の10秒間にA〜DのZONEボタンを操作。
5. ボーナスゲーム中はBET不要。追加BETはCOLOR BONUS配当のみを増やす。
6. RIDE GAMEが表示された場合は、獲得メダルを使って挑戦できる。

## Tuning values

非公開・推定パラメータは `index.html` 内の `GAME_CONFIG` にまとめています。主な項目はエントリーベット、初期オッズ、BET/オッズ上限、リング別抽選重み、RETURN率、4球目黄率、5球目赤率、BET抽選比率、ルーレット発生率、COLOR BONUS倍率、RIDE上限です。実機映像や追加資料が得られた場合に調整できます。

## Run locally

`index.html` をブラウザで開くだけです。外部Webフォントを除き、追加ライブラリやビルド工程は不要です。

## GitHub Pages

mainブランチのルートを公開する設定を想定しています。mainへのpush後、GitHub Pagesの標準ビルド・デプロイが実行されます。

## Accuracy / known approximations

公開されているルール説明をもとに主要なゲームフロー・配当・FEATURE・ボーナス・ライドを実装していますが、以下は実機との完全一致を確認できていない近似部分です。

- 8サテライト共通抽選ではなく、1人用の簡略版です。ルーレットチャンスも自分のサテライトに当選する簡略モデルです。
- ターンテーブルの物理挙動、ポケット入賞確率、RETURN率、ボール色確率は設定値による抽選モデルです。
- BETごとのオッズ・FEATURE抽選確率、P/O設定や放出・回収の波は非公開情報のため近似です。
- スーパーラインは12ラインからランダム2本、SLASH追加ラインも公開情報をもとにした再構成です。
- 4-DIAMOND / 5-SPOTSのマス割り当てと回転順は公開説明から再構成したものです。実機映像による完全一致の検証は未実施です。
- COLOR BONUS倍率（初期値2/6/16）とボーナスオッズ分布は設定用の近似値です。
- BET上限・各種確率は店舗設定や実機個体の設定差を反映していません。
- SEGA純正の画像・音声・演出素材は使用していません。

本作はファンメイド作品であり、SEGA公式ではありません。実機プログラムやROMの再現ではありません。

## References

- [SEGA official product page](https://www.sega.jp/history/arcade/product/7994/)
- [SEGA official game rules](https://bingogalaxy.sega.jp/game.html)
- [SEGA official control guide](https://bingogalaxy.sega.jp/sousa.html)
- [SEGA official RIDE GAME guide](https://bingogalaxy.sega.jp/ride.html)
- [BINGO GALAXY detailed rules and feature guide](https://bingo29.ame-zaiku.com/bronze.htm)
