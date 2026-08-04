# muktabodha-corpus

Muktabodha Indological Research Institute のSearchable E-text Library（IAST版一括配布）全499件から本文を抽出したプレーンテキスト・コーパスである。シャイヴァ・タントラ文献（カシミール・シャイヴァ、ネパール系写本転写、Śrīvidyā、Śākta、Pāñcarātra、Nātha、Vīraśaiva等）を中核とし、仏教密教文献（Sādhanamālā等）も含む。

## 底本

- 取得元: Muktabodha Digital Library 公式一括配布（cumulative download）IAST版
  https://muktalib7.com/DL_CATALOG_ROOT/MUKTABODHA-LIBRARY-IAST.zip （2026-08-04取得、499件）
- 原機関: Muktabodha Indological Research Institute（新インターフェース: https://muktabodha-digital-library.org/）
- 多くのetextは故Mark S. G. Dyczkowski監修のもと写本から転写されたもの、およびKSTS（Kashmir Series of Texts and Studies）刊本の転写である
- IFP（Institut Français de Pondichéry）共同プロジェクト分（カタログ番号I000##）は一括配布に含まれないため本コーパスにも含まれない

## 構成

texts/ 直下のフラット構成＋catalog.csv。ファイル名は配布時の原名の空白をアンダースコアに置換したもののみ（原名はcatalog.csvのsource_filename列に記録）。

## 整形方針

- 各ファイル冒頭の規格化メタデータヘッダー（####区切り）を除去し、記載情報はすべてcatalog.csvへ転記
- 改行コードをCRLF→LFに統一
- 本文は無加工（転写の非正規化状態——写本どおりの語分割・v/b表記等——を含め一切変更していない）

## catalog.csv

path / source_filename / catalog_no（Muktabodhaカタログ番号M#####） / uniform_title / main_title / secondary_title / author / commentator / editor / source_description（底本情報） / publisher / pub_year / license / chars

書誌はMuktabodhaの各ファイルヘッダーからの機械転記であり未検証である。

## ライセンス

CC BY-NC 4.0（全499件のヘッダーに明記、機械検証済）。利用の際はMuktabodha Indological Research Instituteへの帰属表示を行うこと。詳細はNOTICE_MUKTABODHA.mdを参照。

## 姉妹リポジトリ

- [pali-corpus](https://github.com/tokushige-koyasan/pali-corpus) — パーリ語（VRI、217件）
- [kanseki-corpus](https://github.com/tokushige-koyasan/kanseki-corpus) — 漢訳仏典密教部類（CBETA、681件）
- [kr5-corpus](https://github.com/tokushige-koyasan/kr5-corpus) — 道教文献（Kanripo KR5、1,650件）
- [gretil-corpus](https://github.com/tokushige-koyasan/gretil-corpus) — サンスクリット等（GRETIL、784件）
- [sarit-corpus](https://github.com/tokushige-koyasan/sarit-corpus) — インド学TEI（SARIT、83件）
- [dcs-corpus](https://github.com/tokushige-koyasan/dcs-corpus) — 梵語解析コーパス（DCS、270件）
