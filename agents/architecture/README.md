# 職域圖譜專案架構

這個 Bun workspace 將蒐集、職類判讀與網頁分成三個 package。調整資料來源先看 [collector](../../apps/collector/README.md)，調整一個職類的判讀再看 [domain](../../packages/domain/src/analyze.ts)。

1. [collector CLI](../../apps/collector/src/cli.ts) 逐個查詢範圍呼叫 [TaiwanJobs adapter](../../apps/collector/src/taiwanjobs.ts)。Adapter 解析 CSV 並呼叫 domain 的 `analyzeJob`。每次觀測保留時間、範圍與蒐集狀態，讓下游查詢能區分完整與截斷批次。
2. [saveObservation](../../apps/collector/src/store.ts) 將單次觀測寫入同一筆資料庫交易，失敗則 rollback。[首頁](../../apps/web/app/page.tsx) 呼叫 `loadMarket()`；[歷史趨勢 API](../../apps/web/app/api/market/history/route.ts) 則把篩選條件交由 [getMarketHistory](../../apps/web/lib/market.ts) 查詢。調整分母或去重時可從 [SQL](../../apps/web/lib/market-sql.ts) 追到查詢結果。
3. [履歷工作室](../../apps/web/app/resume/studio.tsx) 的另一條流程從[瀏覽器檔案匯入](../../apps/web/app/resume/import-document.ts) 開始。使用者確認素材後才傳給[產生 API](../../apps/web/app/api/resume/generate/route.ts)。本機驗收使用虛構履歷。
4. 從根目錄執行 `bun run typecheck`、`bun run test` 與 `bun run build`。網站操作測試需在 build 後啟動 web server，再依 [Verify platform](../../.github/workflows/verify.yml) 執行 Playwright smoke。
