# Speaking Clock

一個在瀏覽器執行的語音報時工具，使用 Astro 建置靜態頁面，並以 Web Speech API 播報目前時間、定時提醒與療癒語錄。專案保留了 Clean Architecture 的分層實驗與 TDD 測試範例，適合當作小型前端架構練習與個人工具使用。

線上版本：<https://tboydar.github.io/speaking-clock-20260123/>

## 功能亮點

- 12 小時制數位時鐘，每秒更新並顯示 AM/PM
- 手動語音報時，支援繁體中文與英文
- 自動報時，可設定 1 到 60 分鐘的間隔
- 可調整語言、語速與音量，設定會存入瀏覽器 localStorage
- 待辦提醒：指定時間到達後顯示提醒並每分鐘語音提示，直到手動關閉
- 激勵語錄輪播；另可開啟荷歐波諾波諾語錄，每分鐘隨機朗讀一句
- 深色玻璃質感介面，包含響應式與鍵盤 focus 樣式
- Vitest 單元測試涵蓋語音報時 use case 的核心規則

## 技術棧

| 類別 | 技術 |
| --- | --- |
| 框架 | Astro 5（靜態輸出） |
| 主要實作 | Vanilla JavaScript；部分 domain/infrastructure 模組以 JSDoc 補充型別 |
| 測試 | Vitest、jsdom |
| 語音 | Web Speech API（`speechSynthesis` / `SpeechSynthesisUtterance`） |
| 儲存 | localStorage |
| 樣式 | 自訂 CSS |
| 部署 | GitHub Actions + GitHub Pages |

## 快速開始

建議使用 Node.js 20（與 GitHub Actions 相同）。

```bash
npm ci
npm run dev
```

開發伺服器啟動後，依終端機顯示的網址開啟頁面。第一次使用語音功能時，請先點擊「播報時間」，讓瀏覽器取得明確的使用者互動。

### 常用指令

```bash
npm run dev            # 啟動 Astro 開發伺服器
npm run build          # 執行 astro check && astro build
npm run preview        # 預覽建置結果
npm run test:run       # 單次執行 Vitest
npm test               # 啟動 Vitest watch 模式；CI 環境會單次執行
npm run test:ui        # 開啟 Vitest UI
npm run test:coverage  # 產生測試覆蓋率報告（目前缺少 @vitest/coverage-v8）
```

## 使用方式

1. 點擊「播報時間」立即朗讀目前時間。
2. 點擊「設定」調整：
   - 語言：繁體中文或 English
   - 語速：0.5 到 2.0
   - 音量：0 到 1.0
   - 自動報時間隔：1 到 60 分鐘
   - 是否啟用語音報時
   - 是否啟用荷歐波諾波諾語錄
3. 在「待辦提醒」輸入時間與內容，按下新增。時間到達後，提醒會持續每分鐘播報，直到按「關閉提醒」或勾選完成。

### 瀏覽器儲存資料

應用使用兩個 localStorage key：

| Key | 內容 |
| --- | --- |
| `speaking-clock-settings` | 語言、語速、音量、自動報時與語錄開關 |
| `speaking-clock-reminders` | 待辦提醒時間、文字、完成與響鈴狀態 |

清除瀏覽器網站資料會同時清除這些設定與提醒。

## 專案結構

```text
.
├── src/
│   ├── pages/
│   │   └── index.astro                 # 目前實際執行的頁面與瀏覽器端應用邏輯
│   ├── styles/
│   │   └── global.css                  # 全域樣式、深色主題與響應式設計
│   ├── domain/                         # JSDoc 註記的領域層 JavaScript 模組
│   │   ├── entities/
│   │   ├── ports/
│   │   └── usecases/
│   │       └── __tests__/              # SpeakTimeUseCase 的 Vitest 測試
│   └── infrastructure/
│       └── adapters/                   # Web Speech API、時間與 localStorage adapters
├── public/
│   ├── favicon.svg
│   └── healing-quotes.json             # 荷歐波諾波諾語錄資料
├── src-backup/                         # 早期 TypeScript 版本備份，不是目前執行路徑
├── scripts/                            # 版本號與 commit 輔助腳本
├── findings.md                         # 需求與技術研究紀錄
├── progress.md                         # 開發進度紀錄
├── task_plan.md                        # 原始開發計畫
├── astro.config.mjs                    # Astro site/base 設定
├── vitest.config.ts                    # Vitest 設定
└── .github/workflows/                  # 測試與 GitHub Pages 部署 workflow
```

## 部署

專案使用 `.github/workflows/deploy.yml` 部署到 GitHub Pages：

1. 推送 `main` 分支，或在 GitHub Actions 手動執行 workflow。
2. Repository Settings → Pages 的 Source 需選擇「GitHub Actions」。
3. `astro.config.mjs` 目前設定：
   - `site`: `https://tboydar.github.io`
   - `base`: `/speaking-clock-20260123`

若要部署到其他 GitHub Pages 專案，需依目標 repository 調整 `site` 與 `base`。

## 測試與目前狀態

2026-11-28 在 macOS 本機以 Node.js v26.13.1、npm 11.20.0 驗證：

| 項目 | 結果 |
| --- | --- |
| `npm run test:run` | 通過：1 個測試檔、4 個測試案例 |
| `npm run build` | 可完成 Astro 靜態建置 |
| `npx tsc --noEmit` | 通過 |
| `npm run test:coverage` | 失敗：缺少 `@vitest/coverage-v8` |

已知限制：`package.json` 的 `build` 會先執行 `astro check`，但專案尚未把 `@astrojs/check` 列為 devDependency；在未安裝該套件時，Astro 會提示安裝，因此型別檢查流程尚未完全自動化。`test:coverage` 也需要補上 `@vitest/coverage-v8` 才能執行。本任務未變更相依版本或新增套件。

## TDD 流程

專案最初的開發方式是紅-綠-重構循環：先寫失敗測試，再實作功能，最後重構。目前保留的範例測試位於 `src/domain/usecases/__tests__/SpeakTimeUseCase.test.ts`，涵蓋停用時不播報、啟用時播報、中文文案與自訂語速/音量。

## 常見問題

### 為什麼自動報時或語錄有時沒有聲音？

瀏覽器的 Web Speech API 支援程度不同，而且部分瀏覽器會限制尚未有使用者互動前的自動語音播放。請先點擊一次「播報時間」，並確認系統音量、瀏覽器分頁音效與可用語音。

### 這是完整的 PWA 嗎？

目前不是。repo 內沒有 Web App Manifest 或 Service Worker，因此它是可在瀏覽器使用的靜態網頁應用，尚未提供完整的離線安裝型 PWA 功能。

### 語錄內容放在哪裡？

荷歐波諾波諾語錄在 `public/healing-quotes.json`，目前分為 `sorry`、`forgive`、`thanks`、`love` 四類。激勵語錄則直接定義在 `src/pages/index.astro` 的瀏覽器端腳本中。

### `src-backup/` 可以刪掉嗎？

`src-backup/` 是早期 TypeScript 實作與舊版頁面的備份，目前頁面沒有從該目錄載入程式。是否保留取決於是否需要回溯最初的 Clean Architecture TypeScript 範例；本文件僅說明現況，不建議在未確認需求前刪除。

## 開發文件

- `task_plan.md`：原始開發目標與階段規劃
- `findings.md`：需求、研究與技術決策
- `progress.md`：2026-01-23 首次開發 session 的進度與測試紀錄

這三個檔案保留原始 planning-with-files 紀錄；若內容與 README 的「目前狀態」不同，以 README 中較新的驗證結果為準。

## 設計參考

- [Kos Huang's Speaking Clock](https://koshuang.github.io/speaking-clock/) - Clean Architecture 實戰範例
- [shadcn/ui](https://ui.shadcn.com/) - 元件設計風格參考

## 授權

README 原始內容標示為 MIT，但 repository 目前未包含 `LICENSE` 檔案；若要對外明確授權，請補上對應授權檔。

---

Repository: <https://github.com/tboydar/speaking-clock-20260123>
