# 《傷寒金匱藥方分量考》（岡田靜默，文化九年，千葉大學附屬圖書館亥鼻分館，國書 300055052） / Shōkan Kinki yakuhō bunryōkō — Weights and Measures in Edo-Period Readings of Chinese Medical Classics (1812)

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25426538)

本版由 AI 參照原圖補校 1 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

岡田靜默《傷寒金匱藥方分量考》考察江戶時代醫家如何讀解《傷寒論》與《金匱要略》的古代量制。千葉大學藏本分上下兩卷，由江口信成校，卷前並列長短尺度與錢幣圖。對讀圖文、引書和訓點，可研究古代計量單位在日本醫籍中的解釋與傳播。

全冊 69 幅均可定位原圖，提供保留旁訓的逐欄本和漢文閱讀本，含 TXT、JSON、TSV、TEI XML 與 PDF。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。未經人工全文校訂。

Shōkan Kinki yakuhō bunryōkō examines how Edo-period scholars interpreted measures in the Shanghan lun and Jingui yaolue. The Chiba University copy of this work by 岡田靜默, collated by 江口信成, binds two parts together. Drawings of coins and scales, textual citations and Japanese reading marks document the history of measurement in East Asian medicine.

All 69 frames are linked to their images. The package includes a marked transcription and a reading text in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. No full human collation.

**v0.2.1** · [本版 GitHub](https://github.com/poplolioi11/chiba-300055052-yakuhou-bunryoko/releases/tag/v0.2.1) · [系列 DOI](https://doi.org/10.5281/zenodo.25426005) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055052) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055052/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055052-yakuhou-bunryoko)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 第 3 幅右面題書名與書肆，左面起敘。第 6 幅左面起自序，第 10 幅左面起卷上，第 33 幅左面起卷下，第 67 幅左面起跋。
- 第 10 幅右面的圖文以位置分組。右側三對刻度旁字各分兩組，中間各圓圖的題字與圖內錢文另分組，最後列左側上下短條旁字。各組不連成句，圖形及相對長度請看原圖。
- 牌記合題《傷寒金匱藥方分量考》，卷端題《藥方分量考》。第 57 幅右七欄紙損處留疑與缺位，第 66 幅左一欄「和」下原圖有空格，旁有小訓，未補字。第 24 幅兩個家形字皆待考。小訓的寸形、す形及合字𪜈等在逐欄本收錄，請按位置核對。

〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字或訓點，｜分隔並行小字，從右讀起。逐欄本保留旁訓，閱讀本略訓點，雙行小註合讀，正文疑讀保留。獨立的小訓及其疑讀請見逐欄本。○、●、。及頓點保留原書句讀，點形及辨讀可能有別。均照原書，不另加現代句讀。 共 1026 個轉錄單位。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。閱讀本去除訓讀符號，原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

The title panel and preface are at 003, the author’s preface at 006 L, the opening of each part at 010 L and 033 L and the postscript at 067 L. Read the labels in 010 R with the original illustration. The reading edition omits glosses.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 4251 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。獨立於括號外的返點仍在逐欄本，可按欄內字元直接定位。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 110 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 108 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份獨立 AI 讀稿分別保存，逐幅比對原圖，附異讀與處理紀錄。依右至左分欄，第 10 幅圖內文字依位置分組。逐欄本保留可辨訓點和小字，閱讀本略訓，不補現代標點。</p><p>Two independent AI readings were preserved and checked against the images. A decision log is included. Columns run from right to left. Diagram labels on frame 010 are grouped by position. The reading text omits pronunciation and reading-order marks. No modern punctuation is supplied.</p>

## Notes

<p>館藏號 75372。千葉大學著錄文化九年（1812）浪華積玉圃、興文堂本。卷首題《藥方分量考》，跋署文化壬申。研究引用請指明版本和幅欄。原圖另依館方條件，資料集不含掃描。僅供歷史研究。</p><p>Source DOI 10.20730/300055052, shelfmark 75372. Chiba University dates the Naniwa edition to 1812. The shorter title 藥方分量考 opens the text. The dataset does not include the scans. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《傷寒金匱藥方分量考》（岡田靜默，文化九年，千葉大學附屬圖書館亥鼻分館，國書 300055052） / Shōkan Kinki yakuhō bunryōkō — Weights and Measures in Edo-Period Readings of Chinese Medical Classics (1812)*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300055052-yakuhou-bunryoko/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055052-yakuhou-bunryoko/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
