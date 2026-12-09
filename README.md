# BINGO GALAXY 🌌

セガのメダルゲーム「BINGO GALAXY」（2007年稼働）を参考にした、ファンメイドのブラウザ再現ゲームです。オリジナルの画面・演出で、実機の特徴的な5球抽選とスポットビンゴを再現することを目指しています。

## Play

https://kurimob-cmd.github.io/BingoGalaxy/

## Gameplay

- 10枚からBET。練習用クレジットは「+100」で補充できます。
- 抽選は **緑3球 → 黄または緑1球 → 赤または緑1球** の順。
- RETURNは不成立扱いではなく、ボールを再投入します。
- カードは1〜25の25スポット。通常の5列ビンゴではなく、カード上で横・縦に **3・4・5個連続したスポット** が配当対象です。
- 最初の3球がすべて5の倍数以外なら、点灯中のBONUS FREE / BONUS CENTER / SUPER LINE / HYPER LINEなど緑系統の条件が成立します。
- 4球目が黄色かつ5の倍数なら、ODDS UP / SUPER ODDS UP / W-NUMBERS / T-NUMBERSなど黄系統の条件が成立します。
- 5球目が赤かつ5の倍数なら、RED SIDE / RED LENGTH / RED CROSS / RED Xなど赤系統の条件が成立します。
- 点灯したフィーチャーのみ有効。4-DIAMOND / 5-SPOTSの移動系フィーチャーがあるラウンドでは、A〜Dのゾーン操作ができます。
- ボーナスカードの5スポット成立でボーナス獲得。
- 通常ゲームで獲得したメダルを全BETするRIDE GAMEもプレイできます。3スポットの倍率は1.5 / 2 / 3 / 5倍で、4スポットは3倍、5スポットは8倍。
- ルーレットチャンスのSUPER / HYPER相当の強化ラウンドも実装しています。

## Run locally

`index.html` をブラウザで開くだけで遊べます。ビルド工程や外部ライブラリは不要です（Webフォントを除く）。

## GitHub Pages

Repository Settings → Pages → Source: **GitHub Actions** を選択してください。`.github/workflows/pages.yml` で main への push 時に自動デプロイします。

## Accuracy notes

実機のルール資料・プレイヤー向け解説を参考に、スポットビンゴ、色別フィーチャーの発動条件、RETURN、オッズ、ライドゲームを順次近づけています。一方、実機の物理抽選、ゾーン形状と移動制限時間、全ボーナスゲーム（COLOR BONUS / BONUS FEATURE / SUPER STAGE）、ジャックポット、正確な抽選確率・配当テーブルは未完全再現です。ボールの入りやすさやオッズ抽選も遊べるようにした近似値です。

本作はファンメイド作品であり、SEGA公式ではありません。公式の画像・音声・プログラムは使用していません。

---

Made for the joy of playing. ✦
