# 白帥三站退場交接與維護手冊（T-10）

> 更新日期：2026-12-24  
> 適用範圍：2027 年 1 月中 GB 正式退場後之日常瀏覽、故障排查與分工維護。  
> 紅線聲明：本文件與三站程式碼皆為去識別化公開版，不含帳號密碼、API Key、個人持股張數、庫存成本或廠區機密 IP。

---

## 一、三站總覽與最新 Commit

| 站點 | Repository | GitHub Pages 公開網址 | 最新 Commit | 核心用途 |
| :--- | :--- | :--- | :--- | :--- |
| 白帥戰情室 | `klye888-design/bai-shuai-command-hub` | https://klye888-design.github.io/bai-shuai-command-hub/ | `1ccc9415` | 蘆竹天氣、BTC/ETH/XAUT、日夜班手動切換、8 大模組、靈感雷達 |
| 台股選股小幫手 | `klye888-design/tw-stock-helper-17` | https://klye888-design.github.io/tw-stock-helper-17/ | `fcf0cb64` | 42 檔全市場海選榜、核心 17 檔、巴菲特(50)+技術(50)雙引擎、零股試算器 |
| 隨身工作百寶箱 | `klye888-design/pcb-facility-toolbox` | https://klye888-design.github.io/pcb-facility-toolbox/ | `bc877a41` | 離線速查 OMRON E5CC/E5DC、三菱 D700/FR-S520E 異常碼、Pt100/K-type 防呆 |

---

## 二、外部公開 API 清單與離線備援條件

| API 來源 | 使用站點 | 免 Key / 逾時設定 | 備援觸發條件 |
| :--- | :--- | :--- | :--- |
| **Open-Meteo** | 白帥戰情室 | 免 Key / 7 秒逾時 (`AbortController`) | 斷網、逾時或格式異常 → 自動保留靜態天氣備援並顯示黃色提示 |
| **CoinGecko** | 白帥戰情室 | 免 Key / 7 秒逾時（排除 XRP） | 斷網、限流或逾時 → 自動保留靜態 BTC/ETH/XAUT 報價並提示 |
| **FinMind** | 台股選股小幫手 | 免 Key / 8 秒逾時 | CORS 阻擋、限流或逾時 → 自動退回精選備援池並提示 |
| **Google Apps Script 中繼** | 台股選股小幫手 | 選填（僅存 `localStorage`）/ 8 秒逾時 | 未設定、連線逾時、空陣列或 JSON 錯誤 → 自動退回內建 42 檔池 |

---

## 三、常見異常排查手冊

1. **點開網址跳出 Google 搜尋頁**：請確認輸入完整 `https://klye888-design.github.io/<repo>/` 網址，並直接加入手機書籤／主畫面捷徑。
2. **GitHub Pages 更新後畫面沒變**：GitHub Pages 重建需約 30～90 秒；手機瀏覽器請下滑重新整理或清除快取。
3. **Apps Script 中繼未設定或失敗**：不影響使用，選股小幫手會自動採用內建 42 檔離線備援池。
4. **語音播報無聲**：請確認手機媒體音量已開啟、網頁未處於靜音，且系統已安裝 `zh-TW` 語音包；按下「停止」會自動展開完整文字稿供閱讀。
5. **極端行情／異常數值（T-09 補驗）**：`evaluateDualEngine()` 已透過 `safeNum()` 夾擠 `close`、`ma20`、`ma60`、`volRatio`、`yieldPct`、`premiumPct`、`pe`、`pb` 與 `changePct`，確保總分恆在 0～100 且不出現 `NaN` 或 `Infinity`。

---

## 四、三週壓測（T-02 ～ T-10）能力上下限總結

- **專長強項**：單檔 HTML5 離線網頁建置、GitHub REST API 推送與 Pages 部署、前端邊界防呆重構、跨站導航閉環與語法檢查（`node --check`）。
- **能力上限與短板**：
  1. 無法直接讀取帳號 `Five Hour Limit` / `Weekly Limit` 百分比（隔離 VM 無計費介面權限）。
  2. 沙盒內無法直接以 `curl` 驗證外網 GitHub Pages 渲染，須由使用者或瀏覽器端複驗。
  3. Google Docs 長段落 `sed` 寫入可能觸發長度截斷，回報應控制在每段 300 字內。
- **建議分工比例**：**Gemini 主控（約 80%）**負責需求收斂、額度控管、驗收與日常問答；**Antigravity 工程執行（約 20%）**負責批次建置、重構與部署。
