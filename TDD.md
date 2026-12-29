# TDD - 橘貓接星星

## 驗收項目（實作前/後對照）

### 正常情境
- [x] 首頁可開啟，顯示標題「橘貓接星星」、分數 0、生命 ❤❤❤、開始按鈕
- [x] 點「開始遊戲」後 overlay 隱藏，遊戲開始
- [x] 星星掉落、橘貓可左右移動、接到星星分數增加（實測 2 秒後 score=1）
- [x] 遊戲結束畫面可顯示分數與再玩一次（程式邏輯具備；煙霧測試驗證流程）

### 邊界與異常
- [x] 手機/桌機無橫向或縱向溢出（overflow X/Y = 0）
- [x] 無外部資源依賴（離線可開）
- [x] 無主控台致命錯誤（Playwright 監聽 pageerror/console error = 0）

### 資安與弱掃（M5 輕量）
- [x] 無密鑰/Token/個資（grep 掃描 NONE_FOUND）
- [x] 無外部 CDN/外部連結/外部 fetch（grep 掃描 NONE_FOUND）
- [x] HTML 結構解析正常（HTML_PARSE_OK）
- [x] 無使用者輸入送後端（無後端）

### 部署與封裝預設驗證
- [x] 本地 HTTP 200 可開（127.0.0.1:8765 與 192.168.72.119:8765）
- [x] 手機尺寸截圖（390x844）已產出
- [x] 電腦尺寸截圖（1440x900）已產出
- [ ] GitHub Pages 部署連結（待使用者確認公開上線；目前無 git remote）

### 零技術體驗（30 秒測試）
- [x] 畫面無工程術語，看到「開始遊戲」即可玩
- [x] 手機按鈕/拖曳可操作，電腦方向鍵可操作
- [x] 一鍵「再玩一次」可重來

## 實跑證據
- `evidence/desktop-start.png`（桌機起始）
- `evidence/desktop-gameplay.png`（桌機遊玩中）
- `evidence/mobile-start.png`（手機起始）
- `evidence/mobile-gameplay.png`（手機遊玩中）
- `evidence/mobile-gameplay2.png`（手機操作後）
- `evidence/scan.txt`（靜態掃描結果）
- Playwright 煙霧測試輸出：SMOKE_TEST_PASS（見交付報告）
