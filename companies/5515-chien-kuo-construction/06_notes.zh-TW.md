# 研究筆記

> 目前觀點：[2026-11-16 核心 EPS 重估](model/2026-11-16-core-eps-refresh.md)。下方較早估計為歷史，以最新日期更新為準。

<!-- 衍生繁體中文閱讀版；英文原檔 `06_notes.md` 是唯一 canonical source。若內容衝突，以英文版為準。 -->

## 2026-09-09 — 近期開工

- **類型：** Fact。
- **來源：** *Sustainability and Company News*, Chien Kuo Construction Co., items dated 2026-05-26, 2026-05-27, and 2026-07-09, <https://www.ckgroup.com.tw/zh-TW/sustainable.html>, accessed 2026-09-09.
- **觀察：** 公司公告南紡仁德科學園區一期、金華特區社宅及經濟部統包工程開工。
- **可能機制：** 延長營收認列並分散客戶組合。
- **目前意義：** 支持施工能見度，但未揭露歸屬合約金額、毛利，亦不確定是否已列入 4 月 backlog。
- **下一步：** 與 Q3 新增訂單、未履約義務及合約組合調節。
- **晉升目標：** 驗證後更新 `03_growth_drivers.md`。

## 2026-09-09 — 8 月營收尚未列入官方表格

- **類型：** Evidence-availability fact。
- **來源：** *August 2026 Monthly Revenue Table*, Taiwan Stock Exchange/MOPS, table generated 2026-09-09, <https://mopsov.twse.com.tw/nas/t21/sii/t21sc03_115_8_0.html>, accessed 2026-09-09.
- **觀察：** 查詢時尚未出現 5515。
- **目前意義：** 模型資料截止仍為 2026-07。
- **下一步：** 法定申報期限後重查。
- **晉升目標：** `03_growth_drivers.md`、`04_eps_model.md`。

## 2026-09-09 — FVTPL 利益來源範圍縮小

- **類型：** Fact plus bounded inference。
- **來源：** 建國 2026 Q1／Q2 合併財報、金谷創投 MOPS 處分公告及櫃買中心合聖交易公告；accessed 2026-09-09。
- **觀察：** H1 TWD 724.1 million FVTPL 利益中，Q2 貢獻 TWD 665.4 million。金谷創投 Q2 淨利約 TWD 337.9 million；其合聖科技剩餘持股在開始興櫃交易前後，每股隱含帳面價值約由 TWD 60 升至 TWD 514。
- **可能機制：** 興櫃／上市股票重估及科技、股票、多重資產基金利益進入合併損益。
- **目前意義：** 合聖與金谷是重大線索，但財報仍無法完整逐檔歸因。兆聯實業 TWD 292.2 million 累計處分利益跨越數季，不等同 Q2 損益。
- **下一步：** 取得逐資產 FVTPL 損益橋接及合聖交易歷史。
- **晉升目標：** 2026-09-09 已更新 `02_financials.md`；`Q-2026-003` 維持 `Open`。

## 2026-09-09 — Q3-to-date FVTPL 市場檢查

- **類型：** 以事實及明示代理假設形成的估計。
- **來源：** 證交所及櫃買中心官方市場資料、最新可得基金淨值與建國 2026 Q2 持倉；accessed 2026-09-09。計算保留於 `sources/market_data/2026-09-09-q3-fvtpl-mark.md`。
- **觀察：** 假設單位數不變，七項可直接重估部位合計稅前損失 TWD 79.2 million。另對 TWD 1.662 billion 具名台灣貨幣市場基金採 0.30% 代理報酬，增加 TWD 5.0 million。
- **可能機制：** 合聖科技與泰宗下跌，超過瀚亞及野村科技基金的上漲。
- **目前意義：** Q3-to-date 基準 FVTPL 損失約 TWD 74 million；以簡化稅率 20% 計算，EPS 影響為負 TWD 0.29。若未定價的 TWD 3.173 billion 部位變動正負 3%，EPS 區間擴大為負 TWD 0.67 至正 TWD 0.08。
- **下一步：** 取得實際 2026-09-30 持倉及 Q3 FVTPL 損益；不得把本估算視為季底結果。
- **晉升目標：** 2026-09-09 已納入 `04_eps_model.md`；`A-2026-004` 與 `Q-2026-003` 維持 `Open`。

## 2026-09-10 — 8 月營收缺口已解決

- **類型：** Fact plus model interpretation。
- **來源：** *August 2026 Monthly Revenue*, Taiwan Stock Exchange/MOPS, table generated 2026-09-10, construction category, <https://mopsov.twse.com.tw/nas/t21/sii/t21sc03_115_8_0.html>, accessed 2026-09-10.
- **觀察：** 8 月營收 TWD 638.006 million，去年同期 TWD 667.219 million，MOPS 表列年減 4.37%；1–8 月累計 TWD 5,355.291 million，去年同期 TWD 4,350.935 million、年增 23.08%。
- **目前意義：** 2026-09-09 記錄的資料缺口已解決。8 月較 7 月放慢，但全年 TWD 8.1 billion 基準情境於 9–12 月每月需 TWD 686 million，接近 1–8 月及 7–8 月 run rate；營收及 EPS 情境均不調整。
- **下一步：** 以保守／基準／樂觀情境每月所需 TWD 561／686／786 million 比較 9 月營收；毛利只能等 Q3 財報驗證。
- **晉升目標：** 2026-09-10 已更新 `02_financials.md`、`03_growth_drivers.md`、`04_eps_model.md`。

## 2026-11-16 — 目前核心獲利重估

FVTPL 利益並非自動不得配現金或股票股利。法定盈餘、持續性調整獲利及母公司流動性是不同衡量。FVOCI 未進淨利，不能再扣一次。Q3 來源是內含無保留核閱報告的 primary inline XBRL；PDF 查詢與公司下載頁未提供完整 Q3 PDF。保留取得 bytes，不可將9月公開報價估值當成實際季末歸因。[2026-11-16 核心 EPS 重估](model/2026-11-16-core-eps-refresh.md)。

## 2026-11-16 — 負面訊號優先序

已觀察：Q3現金小幅轉負／應收淨額較快增加、Q3 FVTPL虧69.844m、營收增速下降（Q3+6.74%、10月+11.29%回升）。未觀察：Q3毛利／接單崩落或新增應收減損。衛武營舊訴訟未解，並非新增損失事件。重取Q3 bytes與既有primary相同，公司新聞頁落後、單日公告覆蓋有限。[有日期風險評估](reports/2026-11-16-negative-signals.md)；未上下修EPS／DPS。

## 2026-11-16 — FVTPL不等於台股

H1組合83.55%為基金受益憑證，含國內貨幣市場及海外曝險；9.73%分類為上市櫃／興櫃股票。基金會計分類不等於穿透地區。歷史9月14日固定持股樣本最大的負面名稱為合聖／泰宗，但實際Q3逐檔虧損仍未知，不把舊樣本升格為69.844m淨損的已驗證解釋。[組合證據與限制](reports/2026-11-16-fvtpl-exposure-attribution.md)。
