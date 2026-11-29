# 《醫學辨害》訓點編碼說明

底本為京都大學附屬圖書館富士川文庫藏《医学弁害》，延寶九年（1681）刊，イ/83，RB00000903。圖幅依館方 IIIF 序列定位。「第幾幅」是影像次序，與原刊版心葉碼分開。 [原件書目與 IIIF](https://rmda.kulib.kyoto-u.ac.jp/item/rb00000903)

漢文大字維持原刊直欄讀序。每筆訓點以所在欄和同欄漢字字位定位，保存單一漢字左右兩側的小字。一側出現數項時分項保留。左、右相對於該漢字，與對開影像的左半、右半無關。位置和功能分開記錄。無法確定是振假名、送假名或再讀時，保留較廣義的假名類別。如原圖寫片假名、無濁點、重文號或歷史假名，按辨到的原形記錄。大字以外可辨的版心、雙行小註、頁眉字訓另列。 [國立國語研究所《尚書》訓點資料庫](https://cid.ninjal.ac.jp/kunten-syousyo3/)｜[日本語歷史語料庫的左右兩訓實例](https://clrd.ninjal.ac.jp/chj/doc/abstract-kanbun-202603.pdf#page=6)

## 檔案讀法

- **JSON**　在 `kunten_with_character_anchors` 中，`unit` 是大字欄、`unicode_offset_zero_based` 是從 0 起算的 Unicode 碼點位置，`anchor_id` 是對應字位的識別碼。同字不同訓點各有 `id`。`side` 與 `alignment` 分別為橫向和縱向相對位置，`ordinal` 是同字、同位置、同類項目的分項序號。它不表示一讀、再讀的順序。能從原圖定位的小字另有原圖像素範圍 `bbox_px`，其餘留空。原刊與手寫能判定時記在 `source_layer`。
- **TXT**　每筆假名或返點的獨立小註行列出欄號、從 1 起算的字位及相對於漢字的左右位置。讀取欄號後以 Tab 區隔的行，可直接取得原刊大字。
- **TEI XML**　以 `<ruby>` 中的 `<rb xml:id="…">` 標識本字，`<rt place="right">` 與 `<rt place="left">` 分別承載兩側假名；返點以有 `target` 的 `<metamark function="kaeriten">` 連到同一字位。上下偏移與原刊／墨筆層在 `rend` 中另記。閱讀器宜按直排解讀左右。 [TEI P5 §3.4.2](https://tei-c.org/release/doc/tei-p5-doc/en/html/CO.html#COHTGRB)｜[慶應大學東亞 TEI 指南](https://teikem.kemco.keio.ac.jp/eajguidelines/textbody#chap5)｜[W3C 日本語組版要件](https://www.w3.org/TR/jlreq/#choice_of_sides_for_ruby_with_respect_to_base_characters)
- **符號與疑讀**　`㆑` 是 Unicode 返點，`レ` 是片假名。避免用 NFKC 處理忠實轉錄。未辨字位可見 `□`，在 TEI 正文顯示為 `<gap>`。尚未確立訓讀功能的所見符號另錄，並保留回圖路徑。 [Unicode 漢文訓點表](https://www.unicode.org/charts/PDF/U3190.pdf)

## 本書實例

館方第 81 幅、左半第六欄第 1 字「未」。原圖「未」的右下見「タ」、左側見「ス」，另有一個左下返點「㆑」。這三筆各自錨定同一個「未」。文字檔可在 `p0081-L06` 讀到三筆，XML 中兩筆假名帶不同的 `place`。青空文庫的再讀文字例可對照這種雙側記法，各底本的片假名仍按原圖記錄。 [青空文庫訓點記法](https://www.aozora.gr.jp/annotation/kunten.html)

## 跨字縱點

原圖可辨的短縱線若連接兩個或以上漢字，JSON 的 `anchor_ids` 依欄內順序列出各字位，`anchor_id` 指向起點。TXT 的小註行以起訖字位表示範圍。TEI 用 `<metamark function="tateten">`，`target` 列出所有相連字的識別碼。資料以 `㆐` 表示此類已定位的縱點，線條的原貌可回查相應圖幅。

第 238 幅右半第五欄，篇題「水土可擇論第十六」的「水」與「土」右側有短縱線，起訖字位是 1 和 2。卷三前半仍待補查同類符號。殘墨或功能待辨的線條保留在觀察紀錄中。

此說明對應 v0.1.0（館方第 1–293 幅）。各頁的覆核狀態請見逐幅覆蓋表。
