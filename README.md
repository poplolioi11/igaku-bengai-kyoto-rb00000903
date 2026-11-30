# 《醫學辨害》（1681）前九冊轉錄與訓點資料

《醫學辨害》（*Igaku bengai*）是宇治田友春（雲菴）撰寫的江戶前期漢文醫書，刊於延寶九年（1681）。書中從經書、醫理及病證等題展開論辨。原刊所附假名、返點和縱點保留了日本讀者訓讀漢文的線索，可供日本醫學史、漢文閱讀史與書籍史研究。底本為京都大學附屬圖書館富士川文庫藏《医学弁害 12巻序目1巻》，請求記號イ/83，館藏號 RB00000903。 [館方書目](https://rmda.kulib.kyoto-u.ac.jp/item/rb00000903) · [IIIF 影像索引](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00000903/manifest.json)

v0.2.0 收錄原書前九冊，即序目與卷一至卷八，對應館方第 1–548 幅。這次由 v0.1.0 的第 1–293 幅擴充，並補充既有幅次的旁訓及副文本。收錄 8,946 個文字單元、179,463 筆字位註記和 308 組雙行小注。原圖與覆核範圍可依圖幅和欄號查對。 [v0.1.0 發行版](https://github.com/poplolioi11/igaku-bengai-kyoto-rb00000903/releases/tag/v0.1.0)

## 下載與閱讀

| 檔案 | 用途 |
|---|---|
| [`igaku-bengai-v0.2.0-reading.txt`](data/igaku-bengai-v0.2.0-reading.txt) | 正文讀本，依原直欄順序排成可連讀的 UTF-8 文字。正文跨欄、跨幅連讀，分段並補入暫定現代標點。正文原有假名和缺字照錄，附訓與印記另存。 |
| [`igaku-bengai-v0.2.0.txt`](data/igaku-bengai-v0.2.0.txt) | 逐幅定位版，保留欄號、字位、左右方位及另錄小注與副文本。 |
| [`igaku-bengai-v0.2.0.json`](data/igaku-bengai-v0.2.0.json) | 結構化原文、字位、原圖連結、來源座標與覆核狀態。 |
| [`igaku-bengai-v0.2.0.tei.xml`](data/igaku-bengai-v0.2.0.tei.xml) | TEI XML，提供正文、字旁假名、返點、跨字縱點和副文本的機讀對照。 |
| [`igaku-bengai-v0.2.0-coverage.tsv`](data/igaku-bengai-v0.2.0-coverage.tsv) | 逐幅索引，列來源畫布、收錄層次、未辨字位和適用限制。 |
| [原圖記號核對表](data/igaku-bengai-v0.2.0-source-marks.tsv) | 依圖幅、欄號、字位回查形狀與功能未定的記號。 |
| [讀本字位索引](data/igaku-bengai-v0.2.0-reading-ranges.tsv) | 讀本句逗與分段的新增位置、來源欄及字元範圍。 |
| [SHA256SUMS](SHA256SUMS) | 核對固定發行版的檔案及 SHA-256。 |

原圖上的訓點與其他記號依所見形狀及位置分層保存，疑讀和功能未定的符號也保留定位。針對疑似句讀的 17 處原圖記號補錄形狀與位置。部分小圓點落在「肢體」「惡心」等詞內。這批記號功能暫列未定，見 `data/igaku-bengai-v0.2.0-source-marks.tsv`。 整理者在讀本加入的分段、句逗與引號由讀本說明標識，其字位與依據見 `data/igaku-bengai-v0.2.0-reading-ranges.tsv`。查對原字或研究標記時，可由 JSON 或 TEI 的館方畫布連結回到影像。 [館方影像索引](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00000903/manifest.json)

可另讀 [訓點編碼](KUNTEN.md)、[Notes](NOTES.md) 與 [Methods](METHODS.md)。

## 覆核、權利與引用

資料含 AI 輔助轉錄及按原圖覆核。仍有 6 處正文未辨字位。人工檢視的實際範圍為 第 214 幅左半第 7 欄，共一欄。讀字與版面有疑義時，可循幅號和欄號定位，在 GitHub Issues 提供來源與訂正依據。 [意見回報](https://github.com/poplolioi11/igaku-bengai-kyoto-rb00000903/issues)

1681 年原刊原文屬公有領域。館方影像由京都大學提供，使用條件依館方再利用說明。整理者原創編碼及說明在適用著作權與資料庫權利的範圍內採 CC BY 4.0。 [京都大學再利用條款](https://rmda.kulib.kyoto-u.ac.jp/reuse) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

引用時請列版本、DOI、館藏號 RB00000903 及所用圖幅。曲宸宇（Chu, Chen-Yu）整理。《醫學辨害》（1681）前九冊轉錄與訓點資料，v0.2.0。 [本版 DOI](https://doi.org/10.5281/zenodo.24687165) · [全版本 DOI](https://doi.org/10.5281/zenodo.24652828) · [ORCID](https://orcid.org/0009-0003-9738-6914) · [本版 GitHub 發行](https://github.com/poplolioi11/igaku-bengai-kyoto-rb00000903/releases/tag/v0.2.0)

## English

*Igaku bengai* is a work on medicine in Literary Chinese, written by Ujita Tomoharu (Un’an) and printed in early Edo Japan in 1681. Its discussions draw on the classics and address medical concepts and historical descriptions of illness. The printed kana and reading signs make this edition useful for the study of Japanese medical history, kanbun reading practices, and book history. The source is Main Library, Kyoto University, Fujikawa Collection, shelfmark イ/83, item RB00000903. [Library catalogue](https://rmda.kulib.kyoto-u.ac.jp/item/rb00000903) · [IIIF manifest](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00000903/manifest.json)

Version 0.2.0 covers the first nine physical volumes, including the preface and contents volume and volumes 1–8, corresponding to source canvases 1–548. It extends the coverage of version 0.1.0, which ended at canvas 293. This version contains 8,946 text units, 179,463 character-anchored annotations, and 308 groups of small-print parallel notes. The JSON, TEI XML, annotated TXT and coverage table identify the source by canvas and column. The UTF-8 reading file follows the printed column sequence. The reading edition joins continuous prose across canvases and adds tentative editorial punctuation and paragraph breaks. Inline kana remain in the reading text. Interlinear marks and seals are separate. [Version 0.1.0](https://github.com/poplolioi11/igaku-bengai-kyoto-rb00000903/releases/tag/v0.1.0)

Source signs are described by observed shape and position, including signs whose function remains uncertain. Shape and position were documented for 17 source traces considered as possible punctuation. Some dots occur within words. Their function remains uncertain. See `data/igaku-bengai-v0.2.0-source-marks.tsv`. Editorial punctuation and paragraph breaks in the reading file are identified in its documentation; positions and evidence are provided in `data/igaku-bengai-v0.2.0-reading-ranges.tsv`. The data reflect AI-assisted transcription and image-based review. 6 base-text positions remain unresolved. Human checking covered one column, canvas 214, left half, column 7. [Issue tracker](https://github.com/poplolioi11/igaku-bengai-kyoto-rb00000903/issues)

The 1681 source text is in the public domain. Kyoto University supplies the linked images under its reuse terms. Original encoding and documentation are licensed under CC BY 4.0 where applicable. Cite the dataset version, DOI, item RB00000903 and the canvases used. [Library reuse terms](https://rmda.kulib.kyoto-u.ac.jp/reuse) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Version DOI](https://doi.org/10.5281/zenodo.24687165) · [Concept DOI](https://doi.org/10.5281/zenodo.24652828)
