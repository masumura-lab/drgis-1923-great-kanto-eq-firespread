# 関東大震災延焼範囲（東京市・横浜市）

[災害復興GISデータアーカイブ](https://masumura-lab.jp/dr_gis/) のデータセットです。

- 最新版のダウンロード：[Releases](../../releases/latest)。常に `https://github.com/masumura-lab/drgis-1923-great-kanto-eq-firespread/releases/latest/download/<ファイル名>` で最新版を取得できます
- 解説ページ：https://masumura-lab.jp/dr_gis/datasets/drgis-1923-great-kanto-eq-firespread/
- 更新履歴：[CHANGELOG.md](CHANGELOG.md)

<!-- drgis:metadata:start -->
<!-- この範囲は metadata.yml から自動生成されます。直接編集せず、metadata.yml を直して `drgis.py meta` を実行してください。 -->

## データの概要

関東大震災（1923年）の火災による焼失区域を、当時の被害図から作成したデータです。

東京市は『東京市火災動態地圖』をもとにした焼失区域、横浜市は『横浜復興誌』附図「震災被害図」をもとにした焼失区域・倒潰区域・崖崩れ等の範囲と、焼失・損壊した橋梁、被害を受けた堤防を収録しています。

| 項目 | 内容 |
|---|---|
| 対象災害 | 関東大震災（1923年） |
| 対象地域 | 東京市、横浜市 |
| 対象時期 | 1923 |
| 座標系（正本・GeoPackage） | EPSG:6668（GeoJSON は EPSG:4326） |
| 版 | 1.0.0 |
| 作成者 | 益邑明伸（東京都立大学）、石原滉士（東京都立大学）、佐々木里菜（東京都立大学）、市古太郎（東京都立大学） |
| ライセンス | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) |
| DOI | [10.5281/zenodo.25132377](https://doi.org/10.5281/zenodo.25132377) |

### ファイル

| ファイル | 内容 | ジオメトリ |
|---|---|---|
| `drgis-1923-great-kanto-eq-firespread.gpkg` のレイヤー `tokyo` / `drgis-1923-great-kanto-eq-firespread_tokyo.geojson` | 東京市 焼失区域 | Polygon |
| `drgis-1923-great-kanto-eq-firespread.gpkg` のレイヤー `yokohama` / `drgis-1923-great-kanto-eq-firespread_yokohama.geojson` | 横浜市 震災被害区域（焼失区域・倒潰区域・家屋現在区域・崖崩れ） | Polygon |
| `drgis-1923-great-kanto-eq-firespread.gpkg` のレイヤー `yokohama_bridges` / `drgis-1923-great-kanto-eq-firespread_yokohama_bridges.geojson` | 横浜市 被害橋梁 | Point |
| `drgis-1923-great-kanto-eq-firespread.gpkg` のレイヤー `yokohama_levees` / `drgis-1923-great-kanto-eq-firespread_yokohama_levees.geojson` | 横浜市 被害堤防 | LineString |

### 別に提供するファイル

次のファイルはサイズや利用条件の理由でリリースや Zenodo には含めず、別に提供しています。利用条件はファイルごとに示します。

- [1925TokyoShiKasaiDotaiChiZu1.tif](https://masumura-lab.jp/dr_gis/files/drgis-1923-great-kanto-eq-firespread/1925TokyoShiKasaiDotaiChiZu1.tif)（96 MB）：『東京市火災動態地圖』を市古太郎がジオリファレンスした画像（GeoTIFF、2021年12月作成）
  - 利用条件：CC BY 4.0（作成：市古太郎）。原図は文部省震災豫防調査會 編『東京市火災動態地圖 大正十二年九月大震災』（1924年、国立国会図書館デジタルコレクション https://dl.ndl.go.jp/pid/981890 ）。

## 元のデータ（出典資料）

- 文部省震災豫防調査會 編『東京市火災動態地圖 大正十二年九月大震災』, 文部省震災豫防調査會, 川流堂小林又七（發賣）, 1924.9.（国立国会図書館デジタルコレクション） https://dl.ndl.go.jp/pid/981890
- 横浜市『横浜復興誌』第二編「附図 震災被害図」（Wikimedia Commons） https://commons.wikimedia.org/wiki/File:横浜復興誌_付図_震災被害図.jpg
- 市古太郎（2022）「東京市火災動態地図」のデジタイズ作業と考察, 日本建築学会防火部門研究協議会資料「関東大震災と火災延焼動態調査〜その現代的意義と活用方策〜」, pp.29-30

## データ作成方法

東京市：市古太郎がジオリファレンスした『東京市火災動態地圖』のGeoTIFF（2021年12月作成）をもとに、益邑明伸・石原滉士が焼失区域をトレースした（2023年1月）。

横浜市：『横浜復興誌』附図「震災被害図」を佐々木里菜がジオリファレンスし、凡例ごとに範囲・橋梁・堤防をトレースした（2023年5月）。

2026年の移行時に座標系をJGD2011（EPSG:6668）にそろえ、GISソフトが付けた列（OBJECTID・Shape_Length・Shape_Area）を除き、自治体名（City）と凡例（category）の列に整理した。

### 精度・利用上の注意

原図のジオリファレンスとトレースによる位置誤差を含む。

東京市のデータは焼失区域の外形のみで、『東京市火災動態地圖』に描かれた時刻ごとの延焼の進み方は含まない。

原図の不正なジオメトリ（自己交差など）は移行時に修正した。

## 属性の定義

| 列名 | 型 | 説明 |
|---|---|---|
| `City` | 文字列 | 自治体（"Tokyo" / "Yokohama"） |
| `category` | 文字列 | 原図の凡例。横浜市の区域は「焼失区域」「倒潰区域」「家屋現在区域」「崖崩れ」、橋梁は「焼失・全壊」「一部焼失・半壊」。東京市はすべて「焼失区域」。堤防にはこの列はない |

## 関連情報

- 地図：[地図と振り返る関東大震災100年](https://experience.arcgis.com/experience/b200443172c240b1b14bac79fb8e386b)

## 引用

出典として「災害復興GISデータアーカイブ」と記載してください。論文等では CITATION.cff（GitHub の「Cite this repository」）または DOI を使ってください。

<!-- drgis:metadata:end -->
