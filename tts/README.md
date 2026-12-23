# tts：多方言音声合成の評価

客観評価の主な表は [トップの README](../README.md#多方言音声合成の客観評価) に掲載しています．ここには評価条件と，その他の結果をまとめます．

## 評価条件

- **系**：3 つの系を比べます．
  - 原音声：ラジオ放送から切り出した音声です．
  - ベース：追加学習前の公式の sarashina2.2-TTS です．方言ラベルは入力しません．
  - 代表：方言小区画（148）に対応する方言トークンを追加し，LoRA で言語モデル部分を学習したモデルのうち，Dev の損失が最小になった 135,843 step（3 エポック目の終わり）のモデルです．正しい方言ラベルを入力します．
- **参照音声**：ベース・代表のどちらも，言語モデルには参照音声・テキスト対を入力しません．音響生成部には，合成対象と同じ話者の Train の発話を参照音声として与えます．
- **評価データ**：Test のうち，協力者が書き起こしを確認した 195 発話（46 方言小区画，95 話者）です．合成は乱数シード 1〜5 の 5 回行いました．
- **明瞭性**：
  - CER：Parakeet TDT-CTC 0.6B（ja）の認識結果と，人手で確認した書き起こしとの文字誤り率です．
  - Kana-CER：pyopenjtalk でかなに変換し，モーラ単位で求めた誤り率です．
- **自然性**：UTMOS（strong learner）の推定値です．
- **集計**：CER・Kana-CER・UTMOS は，方言小区画ごとに値を求めてから 46 区画で平均しました（マクロ平均）．
  - 区画ごとの値は，区画内の誤り数の総和を文字数（モーラ数）の総和で割って求めました．UTMOS は区画内の平均です．
  - 区画ごとの値はシードごとに求め，5 シードで平均しました．
  - 発話単位のマイクロ平均（`*_micro` 列）も表に残しています．
- **95% 区間**：bootstrap（2,000 回）で求めました．単位は指標によって異なります．
  - CER・Kana-CER・UTMOS：46 方言小区画
  - 話者類似度・F0：195 発話
  - BA：方言大区画で層化した人物
- **方言識別**：原音声のみで学習した識別器で，合成音声を識別しました．BA（balanced accuracy）は区画ごとの再現率の平均です．
  - 方言大区画は 178 発話で評価しました．チャンス水準は 4.8% です．
  - 方言小区画は，方言大区画を既知として，その中の方言小区画から選ばせました．評価は 149 発話で，チャンス水準は 21.6% です．
  - 識別器の詳細は [supplementary/dialect_classifier/](../supplementary/dialect_classifier/) にあります．

## 代表とベースの差

代表 − ベースの差と 95% 区間です．

| 指標 | 差 [95% 区間] |
|---|---|
| CER | −0.4 [−1.7, +1.0] pt |
| Kana-CER | −0.7 [−1.8, +0.4] pt |
| UTMOS | +0.02 [−0.02, +0.06] |
| 原音声との話者類似度 | +0.057 [+0.046, +0.067] |
| F0 相関 | +0.055 [+0.033, +0.078] |
| 方言大区画 BA | +6.3 [+2.9, +9.1] pt |
| 方言小区画 BA | +5.9 [+2.7, +10.3] pt |

明瞭性（CER・Kana-CER）と自然性（UTMOS）には明確な差はなく，方言識別の BA は向上しました．

[CSV](tables/objective_eval_paired_diff.csv)

## 方言小区画別の Kana-CER

![方言小区画ごとの Kana-CER：原音声と合成音声の比較（左）と学習音声時間との関係（右）](figures/kana_cer_original_vs_synth.png)

代表の合成音声の Kana-CER を方言小区画ごとに示します（46 方言小区画，5 シード）．左は原音声（横軸）と合成音声（縦軸）の Kana-CER で，破線は y = x です．右は学習音声時間（対数軸）と Kana-CER の差（合成音声 − 原音声）で，明確な相関はみられませんでした．評価発話が 5 発話の区画（33）と 1〜3 発話の区画（13）を記号で分けています．順位相関の 95% 区間は，方言小区画を単位とする bootstrap（2,000 回）で求めました．

[PDF](figures/kana_cer_original_vs_synth.pdf) ・ CSV：[kana_cer_by_subzone.csv](tables/kana_cer_by_subzone.csv)，[kana_cer_spearman.csv](tables/kana_cer_spearman.csv)

## 方言大区画の混同行列

![方言大区画の混同行列：各マスの 3 列は左から原音声・ベース・代表](figures/confusion_zone_test178.png)

原音声・ベース・代表を方言識別器で識別した結果です（178 発話，合成音声は 5 シードの合計）．各マスの 3 列は左から原音声・ベース・代表です．行は正解の区画，列は予測の区画で，値は正解の区画ごとの予測割合です．括弧内は評価発話数，斜線は評価発話がない区画です．西関東は，学習音声時間が最も長いにもかかわらず，代表でもほとんど識別されませんでした．

[PDF](figures/confusion_zone_test178.pdf) ・ CSV：[original](tables/confusion_zone_test178_original.csv)，[base](tables/confusion_zone_test178_base.csv)，[representative](tables/confusion_zone_test178_representative.csv)，[dialect_identification_ba.csv](tables/dialect_identification_ba.csv)，[regional_results_by_zone.csv](tables/regional_results_by_zone.csv)

## 学習過程と標準語の読み上げ文

- **学習過程**：学習が進むにつれて，teacher forcing での付与ラベル 1 位率（148 候補，Dev 223 発話）は 1.8% から 81.6% に上がりました（[training_progress.csv](tables/training_progress.csv)）．
- **標準語の読み上げ文**：JVS の 10 文では，代表はベースより CER・UTMOS が悪化しました（[standard_japanese.csv](tables/standard_japanese.csv)）．原音声は JVS 100 話者 × 10 文，合成音声は Test の 95 話者 × 10 文です．

`training_progress.csv` の主な列：

| 列 | 意味 |
|---|---|
| `dev_loss` | Dev の損失 |
| `tf_top1` | teacher forcing で付与ラベルの NLL が 148 ラベル中で最小になった発話の割合（Dev 223 発話．言語モデルへの参照なし） |
| `mcd_c_minus_abar` | 方言ラベルへの音響的感度 C − Ā [dB] です．ラベルを替えたときの合成音声間の MCD（ラベル間）から，乱数シードだけを替えたときの MCD（ラベル内）を引いた値です．MCD は第 0 次を除くメルケプストラム（第 1〜34 次）で求めました． |
| `label_response` | C_i > Ā_i となる発話の割合 |
| `mcd_dnat` | 原音声との MCD の差です．別ラベルで合成した音声と原音声の距離から，付与ラベルで合成した音声と原音声の距離を引いた値です． |
| `ba_upper` | 方言大区画 BA（178 発話，5 シード平均） |
| `kana_cer_macro`・`utmos_macro` | Test 195 発話の Kana-CER・UTMOS（マクロ平均） |

学習前（step 0）の行には，teacher forcing と Dev の損失だけを載せています．この段階では方言ラベルの埋め込みが乱数で初期化されているため，合成音声の指標はありません．最後の 2 行は参考値で，ベースと原音声の値です．

## ファイル

| ファイル | 内容 |
|---|---|
| [objective_eval.csv](tables/objective_eval.csv) | 客観評価（論文の表 4 に相当）．CER・Kana-CER・UTMOS（マクロ平均と 95% 区間，マイクロ平均，シード間の最小・最大），方言大区画・方言小区画の BA，原音声との話者類似度（`spk`），F0 の相関・RMSE（`f0_rmse_flat` は平坦な F0 を除いた値） |
| [objective_eval_paired_diff.csv](tables/objective_eval_paired_diff.csv) | 系どうしの差と 95% 区間（`a` − `b`）．区間の単位は `bootstrap` 列に書いてあります． |
| [objective_eval_by_subzone.csv](tables/objective_eval_by_subzone.csv) | 方言小区画ごとの CER・Kana-CER・UTMOS（列名の `__` の後ろが系．natural＝原音声，official_noref＝ベース，lora_s0135843_llm_noref＝代表） |
| [kana_cer_by_subzone.csv](tables/kana_cer_by_subzone.csv) | Kana-CER の図の元データ（方言小区画ごとの学習音声時間，原音声と合成音声の Kana-CER [%]，Kana-CER の差 [pt]，合成音声のシード間の最小・最大） |
| [kana_cer_spearman.csv](tables/kana_cer_spearman.csv) | 学習音声時間と Kana-CER の順位相関，および原音声と合成音声の Kana-CER の順位相関（46 区画と，評価発話が 5 発話の 33 区画） |
| [regional_results_by_zone.csv](tables/regional_results_by_zone.csv) | 方言大区画ごとの学習音声時間・評価発話数・正識別数（論文の表 6 に相当）．合成音声の正識別数と再現率は 5 シードの平均です． |
| [dialect_identification_ba.csv](tables/dialect_identification_ba.csv) | 方言大区画・方言小区画の BA．シードごとの値と，系どうしの差を含みます． |
| `confusion_zone_test178_{original,base,representative}.csv` | 混同行列の件数（行は正解，列は予測）．合成音声は 5 シードの合計です． |
| [training_progress.csv](tables/training_progress.csv) | 学習の各段階の評価（論文の表 5 に相当） |
| [standard_japanese.csv](tables/standard_japanese.csv) | 標準語の読み上げ文の評価と，方言の値との比較 |
| [kana_cer_original_vs_synth.pdf](figures/kana_cer_original_vs_synth.pdf)・[.png](figures/kana_cer_original_vs_synth.png) | 方言小区画別の Kana-CER の図 |
| [confusion_zone_test178.pdf](figures/confusion_zone_test178.pdf)・[.png](figures/confusion_zone_test178.png) | 方言大区画の混同行列の図（論文の図 3） |
