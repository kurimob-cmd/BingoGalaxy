# BINGO GALAXY 🌌

セガのメダルゲーム「BINGO GALAXY」（2007年稼働）を参考にした、ファンメイドのブラウザ再現ゲームです。

## Play

https://kurimob-cmd.github.io/BingoGalaxy/

## Gameplay

- 10枚からBETしてラウンド開始。練習用メダルは「+100」で補充できます。
- 抽選は緑3球 → 黄または緑1球 → 赤または緑1球。RETURNは再投入。
- 1〜25の25スポットカード。横・縦の3〜5連続が配当対象。
- オッズは10〜300のレンジを再現した近似値。3スポットを基準に4スポット×3、5スポット×8（300オッズ時は3000）。
- フィーチャーは点灯したものだけ有効。緑系・黄系・赤系の発動条件と、スラッシュ/4コーナー/移動系を実装。
- ルーレットチャンスのSUPER/HYPER相当ラウンド。
- ボーナスカード成立で次ゲーム無料のボーナスゲーム。COLOR BONUS、BONUS FEATURE、SUPER STAGEの簡易進行を実装。
- ライドゲームは前回獲得メダルを全BET。3スポット倍率1.5/2/3/5、4スポット×3、5スポット×8。
- ライド専用JP：カード上下左右中央の4スポットでBET×50、さらに中心を含む5スポットでSUPER JACKPOT（BET 600以下は30,000枚）。対象位置をカード上に表示。
- スマートフォン・PC対応。単一HTMLで動作。

## Run locally

`index.html` をブラウザで開くだけです。ビルド工程はありません（Webフォントを除く）。

## GitHub Pages

Repository Settings → Pages → Source: **GitHub Actions**。`.github/workflows/pages.yml` が main への push 時にデプロイします。

## Accuracy notes

実機のルール解説とSEGA製品情報を参考に、ゲーム進行・配当・フィーチャー・ボーナス・ライドJPを近づけています。ただし実機の筐体抽選の物理挙動、全てのゾーン共有配置、オッズ/フィーチャー抽選、COLOR BONUSの正確な段階配当、BONUS FEATUREの全抽選、実機と同一のサウンド・演出は未完全再現です。抽選確率や一部配当はプレイ可能にするための近似値です。

本作はファンメイド作品であり、SEGA公式ではありません。公式の画像・音声・プログラムは使用していません。

---

Made for the joy of playing. ✦
