# 醫學辨害（1681）階段轉錄與訓點資料

《醫學辨害》是江戶前期宇治田友春（雲菴）撰寫的漢文醫論。書中討論陰陽、臟腑、經脈等概念，也引述並辨析《內經》《難經》及各家註解。原刊正文旁的小字保留日本讀者閱讀漢文的線索。本資料可用於日本醫學史、東亞漢文閱讀史及訓點研究。

底本為京都大學附屬圖書館富士川文庫藏《医学弁害 12巻序目1巻》，館方羅馬字 *Igaku bengai*，延寶九年（1681）刊，請求記號イ/83，館藏 ID RB00000903。原刊卷題作「醫學辯害」，部分封籤作「醫學辯解」。全件十三冊，共 766 幅館方影像。 [館方書目](https://rmda.kulib.kyoto-u.ac.jp/item/rb00000903) · [IIIF manifest](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00000903/manifest.json)

## v0.1.0 涵蓋範圍

本階段發布涵蓋館方第 1–293 幅，共 4,667 個文字單元、73,971 筆有字位的訓點及附註，另有 308 組雙行小字片段和 402 組副文本標註。第 294–766 幅留待後續版本。

| 實體冊次 | 原書分卷 | 本版範圍 | 覆核情形 |
| --- | --- | --- | --- |
| 1 | 序目 | 1–74 | 序言的訓點只覆核部分欄位。目錄及雙行小字仍有待補。 |
| 2 | 卷一 | 75–127 | 已有逐幅原圖覆核及訓點資料。 |
| 3 | 卷二 | 128–187 | 已有逐幅原圖覆核及訓點資料。 |
| 4 | 卷三 | 188–242 | 已有逐幅原圖覆核及訓點資料。 |
| 5 | 卷四 | 243–293 | 覆核進度到第 293 幅。第 293 幅版心與第 294–303 幅待補。 |

逐幅清單分開記錄主文、字位訓點、雙行小字、版心與其他副文本。訓點欄位尚空的頁面，請依覆蓋表及館方影像判讀。第 214 幅左頁第 7 欄有一次人類對圖抽核，讀字相符。全文尚未經人類雙校或專家審定，未量測辨識準確率。主文有 4 處未辨字位，其他疑讀和局部觀察可依圖幅定位。

## 下載與用法

- [UTF-8 TXT](data/igaku-bengai-v0.1.0.txt) 提供按館方影像次序排列的逐欄大字與獨立訓點行，可全文檢索。
- [JSON](data/igaku-bengai-v0.1.0.json) 保存欄號、文字層、訓點字位、來源頁及可用的原圖座標。假名、返點、縱點及傍註各有定位。
- [TEI XML](data/igaku-bengai-v0.1.0.tei.xml) 使用 TEI P5 標示漢文大字、兩側假名、返點及跨字縱點。格式已通過 TEI P5 4.12.0 schema 驗證。
- [逐幅覆蓋表](data/igaku-bengai-v0.1.0-coverage.tsv) 提供圖幅、正文及各欄位狀態。可用於篩選適合引用或需要補核的頁面。
- [訓點編碼說明](KUNTEN.md) 說明左右兩側的寫法、字位起算與原圖定位。引用時可加上欄位，例如 `p0214-L07`。

## 方法、權利與引用

以館方影像序列固定底本。古籍 OCR 提供初錄候選，視覺模型依原圖轉錄並逐批覆核。保留所見原字、直欄次序，以及可辨的兩側訓點。淡墨透印、缺損與難辨記號在有覆核記錄時個別說明。若要引用具體字形、字位或符號，請循資料內的來源連結回看原圖。成果附有公開格式與來源說明，完整處理流程與重跑工具仍屬私有。

1681 年原刊文本屬公有領域。本資料夾提供轉錄文字、來源定位和編碼，原圖及裁片由館方提供。自製原創編碼資料與說明採 CC BY 4.0 授權。 [權利說明](RIGHTS.md) · [館方再利用條款](https://rmda.kulib.kyoto-u.ac.jp/reuse)

資料整理者為曲宸宇（Chu, Chen-Yu）。引用請註明 **v0.1.0**、館藏 ID **RB00000903** 及相關圖幅或欄位。 [ORCID](https://orcid.org/0009-0003-9738-6914) · [CITATION.cff](CITATION.cff)

**封存與引用**　[版本 DOI 10.5281/zenodo.24652829](https://doi.org/10.5281/zenodo.24652829) · [全版本 DOI 10.5281/zenodo.24652828](https://doi.org/10.5281/zenodo.24652828) · [GitHub v0.1.0 下載](https://github.com/poplolioi11/igaku-bengai-kyoto-rb00000903/releases/tag/v0.1.0)。封存包內的 `SHA256SUMS` 對應固定版本。

可在 [Issues](https://github.com/poplolioi11/igaku-bengai-kyoto-rb00000903/issues) 提供原圖圖幅、左右頁、欄號、現讀及建議讀法。版本將累積更新，已發行的檔案可按版本查回。

## English

*Igaku bengai* is a 1681 early Edo medical treatise by Ujita Tomoharu (Un'an), written in Literary Chinese with Japanese reading marks. It discusses ideas about yin and yang, the viscera and channels, and comments on classical medical works including the *Neijing* and *Nanjing*. The dataset documents the reading of medical kanbun and preserves the relationships between the principal characters and annotations on either side.

Version 0.1.0 covers Kyoto University Main Library's image canvases 1–293 of 766 in Fujikawa Collection item RB00000903 (イ/83), from the prefatory volume through part of textual volume 4. It includes UTF-8 TXT, structured JSON, TEI XML, and per-canvas coverage. The AI-assisted transcription has undergone image-based review to varying depths. The prefatory volume has annotation gaps, and the single human spot check covers one column only. Formats and annotation targets were checked mechanically. Cite by version and image canvas or column. [Source catalogue](https://rmda.kulib.kyoto-u.ac.jp/item/rb00000903) · [IIIF manifest](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00000903/manifest.json)
