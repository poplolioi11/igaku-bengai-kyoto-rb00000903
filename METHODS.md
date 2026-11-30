## 中文

依京都大學 IIIF 館方幅序固定底本、冊次及第 1–766 幅。AI 輔助初錄後逐欄對照原圖，記錄正文、假名、訓點與副文本。正文依每幅右半先、左半後，各半自右向左。尺寸和字位能定位時保留原圖座標與來源連結，未辨項目保留 0 起算的 Unicode 碼點位置或幅欄位置。人類抽核涵蓋第 214 幅左半第 7 欄，共一欄。 [IIIF 影像索引](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00000903/manifest.json)

字旁假名各依相對方位和對應漢字記錄，同字兩側可各有註記。TEI 用 `ruby`、`rb`、`rt` 與 `metamark` 表達旁訓、返點及其他可定位標記。雙行小注與主欄分層保存。有判讀依據的原圖記號按所見記錄。正文讀本另補暫定現代標點與段落。 [訓點編碼](KUNTEN.md)

以 `p0550-L07` 為例，表示第 550 幅左半由右數第 7 欄。原圖記號表以 `unit` 查此欄，`char_position_1based` 為 12，標記第 12 字左上的圓點。`source_image_url` 可回查原圖，有定位框時以 `source_region_px` 定位。讀本字位索引以 `unit_id` 尋找同一欄，`reading_start_zero_based` 與 `reading_end_exclusive` 給出讀本全文從 0 起算、不含終點的 Unicode 碼點範圍。`insertions_json` 的 `after_source_chars` 表示新增內容前已有幾個來源字元，`reading_offset` 是新增內容在讀本全文的碼點位置。原圖記號表中的「未定」表示功能尚待判定。讀本索引的 `rule` 記錄補入標點或分段的依據，例如 `editorial_preface_sample` 表示首篇序文的逐句編輯，`paragraph_after_sentence` 表示在句末增設的分段。

第 4–8 幅、第 489–490 幅的部分段落逐句編輯，其餘依固定文字規則試加現代標點。 長段可在純文字編輯器開啟自動換行，保留原有分段與跨幅連讀。

原圖記號表中，確認為原刊句點的記號共 0 筆。辨識到形狀及位置、功能仍待確認的記號保留為「未定」。例如第 665–667 幅在不同語境出現相近痕記，均可用原圖記號表回查。讀本使用 `source_sentence_dot` 的條件是字下記號已確認為句點，`after_source_chars` 對應記號表的 `char_position_1based`。

核對 13 冊 766 幅的幅序、字位與 JSON／TEI／TXT 的來源對應，並以 TEI P5 4.12.0 schema 驗證 XML。圖幅數包含封面和空白幅。每幅的左右書面分開計，錄有正文或序文的共 1,402 面。讀本的 213,936 個來源字元可透過索引逐欄重建。原刊文字與提供的編碼仍可由幅欄索引回查原圖。 [TEI Guidelines](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/)

## English

The source copy, physical volumes and sequence of canvases 1–766 follow Kyoto University’s IIIF manifest. AI-assisted transcription was checked against the images by column. Each canvas is read right half before left half, with columns ordered right to left. Where recorded, image coordinates and canvas identifiers point back to the source. Character offsets use zero-based Unicode code points. Human spot-checking covered one column, canvas 214, left half, column 7. [IIIF manifest](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00000903/manifest.json)

Kana annotations preserve their position relative to the base character, including cases with marks on both sides. TEI uses `ruby`, `rb`, `rt` and `metamark`. Parallel small-print notes and other paratext are encoded in distinct layers. The editorial reading text adds tentative punctuation and paragraph breaks. [Kunten encoding](KUNTEN.md)

`p0550-L07` identifies column 7 from the right on the left half of canvas 550. In the source-mark table, find this `unit` and `char_position_1based` 12 for the dot above and to the left of character 12. Use `source_image_url` to open the scan and `source_region_px` for its image region when available. Find the same column in the reading index by `unit_id`. The `reading_start_zero_based` and `reading_end_exclusive` fields give its half-open range in Unicode code points from the start of the reading text. In `insertions_json`, `after_source_chars` counts the source characters preceding the addition, and `reading_offset` locates the addition in the reading text. The source-mark status `未定` records an unresolved function. The reading index `rule` describes the basis for each addition. For example, `editorial_preface_sample` denotes punctuation edited sentence by sentence in the first preface, and `paragraph_after_sentence` denotes a paragraph break added at a sentence ending.

Selected passages on canvases 4–8 and 489–490 were punctuated sentence by sentence. Other passages use tentative rule-based punctuation. Enable soft wrap in a plain-text editor to follow long paragraphs and sentences that cross canvases.

The source-mark table records 0 confirmed original sentence dots. Marks with visible form and position and an unresolved function remain locatable by their character anchors, as on canvases 665–667. The reading index uses the rule `source_sentence_dot` only for a verified dot below its character. The shared column identifier and `after_source_chars` correspond to the source-mark table's column and `char_position_1based` fields.

Validation checked canvas order and source alignment across formats, including XML validation against TEI P5 4.12.0. The offset table permits reconstruction of all 213,936 retained source characters from the reading text. [TEI Guidelines](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/)
