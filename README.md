# BINGO GALAXY 🌌

SEGAのメダルゲーム「BINGO GALAXY」（2007年稼働）のルール資料をもとにした、ファンメイドのブラウザ再現版です。単一HTMLで動作します。

## Play

https://kurimob-cmd.github.io/BingoGalaxy/

## Implemented systems

- **BET phase**: 10枚から開始。BET +1 / +10で追加投入し、オッズとFEATUREをランダムに変化・上位化。練習用クレジットは+100で補充。
- **5-ball draw**: 1〜3球目は緑、4球目は黄/緑、5球目は赤/緑。RETURN時はボール色・番号を再抽選。
- **Spot bingo**: 横・縦の3〜5連続を判定。オッズ10〜300、3スポットを基準に4スポット×3、5スポット×8（300オッズ時は×10）。
- **Super lines**: 常時2本の2倍ライン。SUPER LINE / HYPER LINEで追加・強化するラインを実装。
- **Features**: 4-DIAMOND / 5-SPOTS、SLASH BINGO / FULL SLASH BINGO、4 CORNER / HI-RATE 4 CORNER、BONUS FREE / BONUS CENTER、SUPER LINE / HYPER LINE、ODDS UP / SUPER ODDS UP、W-NUMBERS / T-NUMBERS、RED SIDE / RED LENGTH / RED CROSS / RED X。
- **Feature conditions**: 緑は最初の3球が全て5の倍数以外、黄は4球目が黄色かつ5の倍数、赤は5球目が赤かつ5の倍数。
- **Zone control**: 3球確定後、4球目投入前に10秒間A〜Dを操作可能。
- **Roulette chance**: SUPER / HYPERの配当テーブルを反映。
- **Bonus card**: メインカードでビンゴを成立させた3〜5球目の番号を記録。ボーナスカードの5並びで次ゲーム無料のBONUS GAMEへ。複数ラインやボーナス中の再成立でSUPER STAGEへ。
- **COLOR BONUS**: 緑→黄→赤の連続条件と中断を管理。ボーナス中の追加BETはCOLOR BONUS側のみを増額。
- **RIDE GAME**: 通常ゲームの獲得メダルを全BET（初期上限1,000枚）。追加FEATUREなし、基本のZONE操作とSUPER LINEを維持。3スポット倍率1.5 / 2 / 3 / 5、4スポット×3、5スポット×8。
- **RIDE JACKPOT**: カードの上下左右中央4スポットでBET×50、さらに中心を含めた場合はBET600以下でSUPER JACKPOT 30,000枚。
- **Game history**: 直近4ゲームの抽選結果と獲得枚数を表示。

## Run locally

`index.html` をブラウザで開くだけです。ビルド工程はありません（Webフォントを除く）。

## GitHub Pages

Repository Settings → Pages → Source: **GitHub Actions**。`.github/workflows/pages.yml` が main への push 時にデプロイします。

## Accuracy / known approximations

公式サイトとプレイヤー向けルール解説を照合して、ゲームの進行・BET・配当・各FEATUREの発動条件・ボーナスカード・RIDE・JPを実装しています。ただし、以下は実機と同一と断言できない部分です。

- 4-DIAMOND / 5-SPOTSのゾーン割り当て図は公開画像のテキスト説明から構成した近似マップ。共有マス・回転順の完全一致は未検証。
- 2本のSUPER LINEの正確な位置、全SLASHライン配置は近似。
- 実機ターンテーブルの物理挙動、ポケットごとの入賞確率、RETURN率は再現用モデル。
- BET投入ごとのオッズ・FEATURE抽選確率、ルーレット当選率は非公開のため近似。
- COLOR BONUSの段階配当、ボーナスゲームのオッズ抽選は完全な配当表を確認できていないため近似。
- SEGA純正の画像・音声・演出は使用していません。

**完全一致を検証するには、実機のプレイ映像（BET開始から配当・ボーナス終了まで）、ゾーン配置が読める高解像度画像、COLOR BONUSの段階配当表が必要です。** 現在の版は、確認可能なルールを最大限反映した高再現度ファンメイド版であり、ROMや実機プログラムの再現ではありません。

## References

- [SEGA official product page](https://www.sega.jp/history/arcade/product/7994/)
- [SEGA official game rules](https://bingogalaxy.sega.jp/game.html)
- [SEGA official control guide](https://bingogalaxy.sega.jp/sousa.html)
- [SEGA official RIDE GAME guide](https://bingogalaxy.sega.jp/ride.html)
- [BINGO GALAXY detailed rules and feature guide](https://bingo29.ame-zaiku.com/bronze.htm)

本作はファンメイド作品であり、SEGA公式ではありません。
