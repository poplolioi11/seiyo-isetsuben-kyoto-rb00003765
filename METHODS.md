# 方法 · Methods

本版依館方 IIIF 順序編號，涵蓋 2 冊、92 幅。每幅記來源畫布、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。區分和文正文與漢文引文，保留可辨大字片假名、旁側訓讀、墨圈、版心葉碼與重攝記錄。

本機古籍 OCR 僅輔助部分候選讀法，來源文字、混合字體與讀序逐幅依原圖核對。逐幅評估正面印文、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 92 canvases were inspected against the source images with AI assistance. Local OCR supplied some suggestions. Visual review followed all published source canvases.The transcription distinguishes Japanese prose from Classical Chinese quotations, preserving full-size katakana, side readings, visible printed circle marks and folio references. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00003765) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00003765/manifest.json)
