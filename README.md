# 《醫學辨害》（1681）全本轉錄與訓點資料

《醫學辨害》（*Igaku bengai*）是宇治田友春（雲菴）撰寫的江戶前期漢文醫書，刊於延寶九年（1681）。書中論辨醫經、醫理與病證。原刊的假名、返點和其他記號為日本醫學史、漢文閱讀史與書籍史的研究材料。底本為京都大學附屬圖書館富士川文庫《医学弁害 12巻序目1巻》，請求記號イ/83，館藏號 RB00000903。 [館方書目](https://rmda.kulib.kyoto-u.ac.jp/item/rb00000903) · [IIIF 影像索引](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00000903/manifest.json)

v0.3.0 收錄序目及卷一至卷十二，共十三冊，對應館方第 1–766 幅。由前版第 1–548 幅擴及全書，收錄 12,621 個文字單元、273,943 筆字位註記與 308 組雙行小注。 [前版 v0.2.0](https://doi.org/10.5281/zenodo.24687165)

## 下載與閱讀

| 檔案 | 用途 |
|---|---|
| [標點正文讀本](data/igaku-bengai-v0.3.0-reading.txt) | 依刊本欄序連讀的 UTF-8 正文及整理者補入的暫定現代標點。正文原有假名與未辨字位保留。 |
| [逐幅定位 TXT](data/igaku-bengai-v0.3.0.txt) | 依幅、欄、字位查找正文、假名、訓點和副文本。 |
| [逐幅覆蓋表](data/igaku-bengai-v0.3.0-coverage.tsv) | 館方圖幅、文字及註記數量、疑讀和各層的實際記錄狀態。 |
| [讀本字位索引](data/igaku-bengai-v0.3.0-reading-ranges.tsv) | 讀本字元範圍、來源欄、標點及分段的補入位置。 |
| [原圖記號核對表](data/igaku-bengai-v0.3.0-source-marks.tsv) | 逐處加錄的來源記號及其定位，合計 1048 筆。 |
| [完整資料 ZIP](https://github.com/poplolioi11/igaku-bengai-kyoto-rb00000903/releases/download/v0.3.0/igaku-bengai-kyoto-rb00000903-v0.3.0.zip) | 收錄全本 JSON、TEI XML、上述文字及索引和 ZIP 內的 SHA-256 清單。 [本版 Zenodo](https://doi.org/10.5281/zenodo.24699716) |

第 4–8 幅、第 489–490 幅的部分段落逐句編輯，其餘依固定文字規則試加現代標點。 建議在純文字編輯器開啟自動換行，長段可隨視窗寬度閱讀，跨幅連讀也能保留。以 `p0550-L07` 為例，原圖記號表的 `unit` 與讀本字位索引的 `unit_id` 共用此欄號。 [定位方式](METHODS.md)

資料經 AI 輔助轉錄及原圖覆核，仍有 11 處正文未辨字位。人類抽核涵蓋第 214 幅左半第 7 欄，共一欄。原刊正文屬公有領域。以館方連結查閱影像，影像使用依京都大學再利用條款。原創編碼及說明在適用權利範圍內採 CC BY 4.0。 [權利說明](RIGHTS.md) · [訓點編碼](KUNTEN.md) · [Notes](NOTES.md) · [Methods](METHODS.md) · [意見回報](https://github.com/poplolioi11/igaku-bengai-kyoto-rb00000903/issues)

引用時請列曲宸宇（Chu, Chen-Yu）、資料集版本、版本 DOI、館藏號 RB00000903 及使用的圖幅或欄位。 [本版 DOI](https://doi.org/10.5281/zenodo.24699716) · [全版本 DOI](https://doi.org/10.5281/zenodo.24652828)

## English

*Igaku bengai*, by Ujita Tomoharu (Un’an), is an early Edo work on medicine in Literary Chinese, printed in 1681. The printed kana and reading signs support research on Japanese medical history, kanbun reading, and book history. Version 0.3.0 covers all thirteen physical volumes, comprising the preface and contents and volumes 1–12, across source canvases 1–766. The source is held by Main Library, Kyoto University, Fujikawa Collection, item RB00000903, shelfmark イ/83. [Library catalogue](https://rmda.kulib.kyoto-u.ac.jp/item/rb00000903)

The text files and tables are linked above. The ZIP contains the complete JSON and TEI XML alongside the UTF-8 reading text, canvas-aligned transcription, indexes, and checksum manifest. The dataset reflects AI-assisted transcription and comparison with the source images. 11 base-text positions remain unresolved. Human checking covered one column on canvas 214. Cite the editor, version DOI, source identifier, and relevant canvas and column. [Complete ZIP](https://github.com/poplolioi11/igaku-bengai-kyoto-rb00000903/releases/download/v0.3.0/igaku-bengai-kyoto-rb00000903-v0.3.0.zip) · [Version DOI](https://doi.org/10.5281/zenodo.24699716)

Selected passages on canvases 4–8 and 489–490 were punctuated sentence by sentence. Other passages use tentative rule-based punctuation. Enable soft wrap in a plain-text editor to read long paragraphs at the width of your window and follow sentences across canvases. The source-mark table uses `unit` and the reading index uses `unit_id` for the same column identifier, such as `p0550-L07`. [Location example](METHODS.md)
