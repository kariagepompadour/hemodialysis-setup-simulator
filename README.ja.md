# 血液透析 回路組み・チャンバー液面作成・シャント接続シミュレーター
**(Hemodialysis Circuit Setup & Priming Simulator)**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Web%20Browser%20(PC%20%2F%20Smartphone)-green)
![Language](https://img.shields.io/badge/Language-日本語%20%2F%20English-orange)

<table>
<tr>
<td valign="top" width="480">

English: [README.md](README.md)

全自動透析監視装置の普及に伴い、緊急時や気泡混入時に不可欠な**「手動での回路組み立て・クランプ／鉗子操作・ドリップチャンバー液面作成（レベル調整）・プライミング」**の手技を練習できる、ブラウザ完結型の教育用シミュレーターです。

ヘッダー右上の `JP / EN` ボタンで日本語・英語を即座に切り替えられ、操作に迷ったときに次のクリック箇所を丸く点滅表示する**「💡 レクチャー」ボタン**も備えています。

**公開デモ:** https://kariagepompadour.github.io/hemodialysis-setup-simulator/

</td>
<td valign="top" width="320">

<img src="poster_ja.png" width="320" alt="血液透析 回路組み・プライミングシミュレーター ポスター（日本語）">

</td>
</tr>
</table>

> **⚠️ 免責事項 / Medical Disclaimer**  
> 本ツールは教育・手順確認用の学習シミュレーターであり、実際の医療機器の操作や臨床診断・治療の代替となるものではありません。本教材は日本透析医会「透析施設における標準的な透析操作と感染予防に関するガイドライン（六訂版）」および日本透析医学会「透析専門研修指導マニュアル［第6版］」を参照して構成していますが、実際の回路仕様（A液面調整ラインの有無など）やプライミング手順は施設・ダイアライザ（ドライ／ウェット）・装置メーカーにより異なります。実臨床では必ず各施設のマニュアルおよび添付文書に従ってください。

---

## 主な特徴

1. **日英バイリンガルUI (`JP / EN`)**
   - 画面上部のスイッチひとつで、液晶モニタ・クランプ表示・手順ガイド・アラームダイアログがすべて日本語・英語に切り替わります。
2. **「💡 レクチャー」ボタン（次の一手スポットライト機能）**
   - 操作に迷った際、「💡 レクチャー」を押すと現在の状態から次にクリック／タップすべきボタンやクランプを点滅する丸印で囲み、操作理由を表示します。
3. **2つの学習コース切替**
   - **フル工程 (Full Procedure):** 回路パーツ装着・結線 → A側先端エア抜き充填 → A/Vチャンバー液面作成 → 血液側プライミング（青上） → ダイアライザ正位反転（赤上）・透析液側向流充填 → 全クランプ閉鎖 → 患者シャント穿刺針への直接繋ぎ替え・治療開始までの一連の流れを体験。
   - **液面作成訓練 (Level Training):** 回路組み済み状態から即スタートし、30秒で何度でも手動液面作成と鉗子・クランプ操作だけを反復練習可能。
4. **ガイドラインおよび臨床物理に即した連動ロジック**
   - **A側先端（シャントコネクタ側）の事前充填:** Y字分岐ポートからA側先端まで生食を通液し、先端のエア抜き完了後にクランプ閉鎖する標準手順を再現。
   - **チャンバー適正液面（2/3〜3/4）と鉗子操作:** 日本透析医会「[透析施設における標準的な透析操作と感染予防に関するガイドライン（六訂版）](https://www.touseki-ikai.or.jp/htm/05_publish/doc_m_and_g/20231231_infection_control_guideline.pdf)」および日本透析医学会「透析専門研修指導マニュアル［第6版］」に基づき、Aチャンバー出口（鉗子）を閉じた状態でA液面調整ラインを開放し、動・静脈側ともに 2/3〜3/4（約67〜75%）の適正液面を作成する挙動を再現（※圧力ライン未使用回路でA側を100%満液とする施設運用についても注記を併記）。
   - **血液ポンプ運転／停止 (`ポンプ: 運転中 / 停止中`・`Space`キー対応):** 片手操作でも落ち着いてチャンバー液面を止められるよう、実機同様のポンプON/OFFトグルスイッチを搭載。
   - **安全確認チェック:** ステップ実行時に、クランプ状態・ダイアライザの向き・回路接続の抜け・シャントA/V逆接続（再循環リスク）を検証してフィードバックを表示します。
5. **2つのプライミング方式に対応**
   - 通常の**生理食塩水プライミング**と、置換液ポートを使用する**オンライン（生食レス）プライミング**の両方を切り替え可能。

---

## 参考・関連シミュレーター
- **[Virtual Anesthesia Machine — B. Braun Diapact CRRT Simulation（フロリダ大学）](https://vam.anest.ufl.edu/simulations/dialysissimulation.php):** 持続的腎代替療法（CVVH）装置の内部構造を可視化したWebシミュレーション。
- **[OPENPediatrics Peritoneal Dialysis Simulator](https://www.openpediatrics.org/assets/simulator/peritoneal-dialysis-simulator):** 小児腹膜透析手技を学べるバーチャルシミュレーター。

---

## ライセンス・開発者
- **License:** MIT License — Copyright (c) 2026 Kariage POMPADOUR Entertainment Corporation
- **Developed by:** KARIAGEPOMPADOUR