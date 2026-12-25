English Version: [README.en.md](./README.en.md)

# 安雅的 Awesome Claude Skills

這是 [安雅](https://github.com/anyajin6-oss) 的 Claude Skills 倉庫，從 [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) fork 而來，並已同步到上游最新的 `master`。

這裡整理可直接使用的 Claude Skills：有的就在本倉庫資料夾裡，有的是 README 收錄的社群 Skill。你可以用下面的中文目錄挑選，再依快速開始把它們裝進 Claude.ai、Claude Code 或其他支援 Skills 的工具。

- 上游同步基準：`be2a406`
- 先前 fork 停在：`362d354`（2026-01-25）
- `【新同步】`：這次從上游帶進來的項目
- 英文原文請見 [README.en.md](./README.en.md)

---

## 目錄

- [什麼是 Claude Skills](#什麼是-claude-skills)
- [快速開始](#快速開始)
- [Skills 中文目錄](#skills-中文目錄)
- [安雅專屬自訂 Skills](#安雅專屬自訂-skills)
- [如何新增自己的 Skill](#如何新增自己的-skill)
- [授權](#授權)

## 什麼是 Claude Skills

Claude Skills 是一組可重複使用的說明文件與工作流程。每個 Skill 通常是一個資料夾，裡面至少有 `SKILL.md`，用來告訴 AI 遇到某類任務時該怎麼做。

Skill 不是 MCP，也不是單一工具。MCP 負責連上外部系統，工具負責執行動作，Skill 負責規定步驟、順序與注意事項。三者一起用時，Claude 才能穩定完成實際工作。

## 快速開始

### 在 Claude.ai 使用

1. 打開對話中的 Skill 圖示。
2. 從市集加入 Skill，或上傳自訂 Skill。
3. 之後提出相關任務時，Claude 會自動啟用合適的 Skill。

### 在 Claude Code 使用

1. 把 Skill 資料夾放到本機技能目錄：

```bash
mkdir -p ~/.config/claude-code/skills/
cp -r skill-name ~/.config/claude-code/skills/
```

2. 確認 `SKILL.md` 讀得到：

```bash
head ~/.config/claude-code/skills/skill-name/SKILL.md
```

3. 啟動 Claude Code：

```bash
claude
```

### 連接外部 App

若要讓 Claude 真正寄信、開 issue 或發 Slack 訊息，可使用本倉庫的連接器：

```bash
claude --plugin-dir ./connect-apps-plugin
```

接著在 Claude Code 執行：

```
/connect-apps:setup
```

依提示貼上 API key。免費金鑰可到 [Composio dashboard](https://dashboard.composio.dev/login) 申請。完成後重開 Claude，即可開始操作外部服務。更多說明見 [connect](./connect/) 與 [connect-apps](./connect-apps/)。

### 透過 API 使用

可用 Claude Skills API 載入 Skill。細節請看 [Skills API 文件](https://docs.claude.com/en/api/skills-guide)。

---

## Skills 中文目錄

下面依用途分類。本機資料夾可直接點進去看 `SKILL.md`；標成「外部 Skill」的項目來自社群倉庫，需要另外安裝。

> 上游英文 README 仍列出約 78 個 `./xxx-automation/` 精選自動化 Skill，但這些資料夾在目前 `master` 已不在根目錄。本頁改列實際存在的 [`composio-skills/`](./composio-skills/) 技能。

### 文件與簡報

- [docx](./document-skills/docx/)：建立、編輯與分析 Word 文件，支援修訂、註解與格式保留。
- [pdf](./document-skills/pdf/)：擷取 PDF 文字與表格、合併分割、填寫表單並產出新檔。
- [pptx](./document-skills/pptx/)：建立與修改簡報、版面、講者備註與內容結構。
- [xlsx](./document-skills/xlsx/)：處理試算表公式、格式、資料分析與圖表。
- [Markdown to EPUB Converter](https://github.com/smerchek/claude-epub-skill)：把 Markdown 與對話摘要轉成可閱讀的 EPUB 電子書。（外部 Skill）
- **【新同步】** [Master Claude for Legal](https://github.com/sboghossian/master-claude-for-legal)：法律團隊用技能包，涵蓋 NDA 分流、多方版本比對、引用查核與會議簡報。（外部 Skill）

### 內容創作與行銷

- [content-research-writer](./content-research-writer/)：協助研究、加註來源、改寫開頭，並逐段回饋文章與電子報。
- [twitter-algorithm-optimizer](./twitter-algorithm-optimizer/)：依 Twitter／X 開源演算法分析推文，改寫以提高觸及與互動。
- [competitive-ads-extractor](./competitive-ads-extractor/)：從廣告資料庫擷取競品廣告，分析訴求、場景與素材手法。
- [domain-name-brainstormer](./domain-name-brainstormer/)：發想網域名稱，並檢查 .com、.io、.dev、.ai 等是否可註冊。
- [internal-comms](./internal-comms/)：依公司慣用格式撰寫內部溝通，如 3P 更新、週報、FAQ 與事故說明。
- [brand-guidelines](./brand-guidelines/)：把 Anthropic 官方品牌色與字體套用到簡報、文件與其他產出。
- **【新同步】** [Brand Build Skills](https://github.com/rampstackco/claude-skills)：涵蓋品牌、設計、內容、SEO、成長與研究的 59 個網站生命週期 Skill。（外部 Skill）
- [article-extractor](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/article-extractor)：從網頁擷取完整文章正文與中繼資料。（外部 Skill）
- [brainstorming](https://github.com/obra/superpowers/tree/main/skills/brainstorming)：用結構化提問把粗略想法收斂成完整方案。（外部 Skill）
- [NotebookLM Integration](https://github.com/PleasePrompto/notebooklm-skill)：讓 Claude Code 直接對 NotebookLM 提問，答案只根據已上傳文件。（外部 Skill）

### 設計與影音

- [canvas-design](./canvas-design/)：依設計理念產出 PNG／PDF 海報、視覺作品與靜態設計。
- [theme-factory](./theme-factory/)：為簡報、文件、報告與 HTML 頁面套用 10 組專業配色與字體主題。
- [image-enhancer](./image-enhancer/)：提升圖片與截圖的解析度、銳利度與清晰度。
- [slack-gif-creator](./slack-gif-creator/)：製作符合 Slack 尺寸限制的動態 GIF 與表情動畫。
- [video-downloader](./video-downloader/)：下載 YouTube 影片，可選畫質、格式，或只取 MP3 音訊。
- **【新同步】** [anydesign](https://github.com/uxKero/anydesign)：分析圖片、網址或 Figma，產出可交給其他 AI 工具重建的 design.md。（外部 Skill）
- [imagen](https://github.com/sanjay3290/ai-skills/tree/main/skills/imagen)：用 Google Gemini 產圖，適合 UI 草稿、圖示、插畫與視覺素材。（外部 Skill）
- [youtube-transcript](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/youtube-transcript)：抓取 YouTube 逐字稿並整理摘要。（外部 Skill）
- **【新同步】** [swiftui-design-skill](https://github.com/wholiver/swiftui-design-skill)：SwiftUI 前端設計規範，強調避免套版感並提供評審準則。（外部 Skill）
- **【新同步】** [Pixelbin-Media-Generation](https://github.com/anandpareek-hub/pixelbin-claude-skill)：用 Pixelbin API 產生與編輯圖片、影片，並協助做視覺頁面。（外部 Skill）

### 開發與測試

- [artifacts-builder](./artifacts-builder/)：用 React、Tailwind、shadcn/ui 製作較複雜的 claude.ai HTML artifacts。
- [changelog-generator](./changelog-generator/)：從 git commit 自動整理成給使用者看的版本更新說明。
- [webapp-testing](./webapp-testing/)：用 Playwright 測試本機網頁、除錯 UI、截圖並查看瀏覽器紀錄。
- [langsmith-fetch](./langsmith-fetch/)：從 LangSmith 抓取 LangChain／LangGraph 執行軌跡，協助除錯代理人。
- [developer-growth-analysis](./developer-growth-analysis/)：分析近期 Claude Code 對話，找出開發習慣與學習缺口，並可把成長報告寄到 Slack。
- **【新同步】** [building-blog](https://github.com/BuildShipGrowRepeat/nextjs-sanity-blog-skill)：為 Next.js + Sanity 網站規劃並建立 SEO、多語系部落格。（外部 Skill）
- **【新同步】** [Chrome Relay](https://chrome-relay.kushalsm.com/)：透過本機橋接操作你已登入的 Chrome 工作階段。（外部 Skill）
- [Claude Code Terminal Title](https://github.com/bluzername/claude-code-terminal-title)：讓每個 Claude Code 終端機標題顯示目前工作內容。（外部 Skill）
- [D3.js Visualization](https://github.com/chrisvoncsefalvay/claude-d3js-skill)：教 Claude 製作 D3 圖表與互動資料視覺化。（外部 Skill）
- [FFUF Web Fuzzing](https://github.com/jthack/ffuf_claude_skill)：整合 ffuf，協助執行網站模糊測試並分析結果。（外部 Skill）
- [finishing-a-development-branch](https://github.com/obra/superpowers/tree/main/skills/finishing-a-development-branch)：引導完成開發分支，並處理後續合併或清理流程。（外部 Skill）
- **【新同步】** [Full-Page Screenshot](https://github.com/LewisLiu007/full-page-screenshot)：用 Chrome DevTools Protocol 擷取完整網頁截圖。（外部 Skill）
- **【新同步】** [great_cto](https://github.com/avelikiy/great_cto)：以 7 個子代理人串起架構、測試、審查、資安、部署的完整開發流程。（外部 Skill）
- [iOS Simulator](https://github.com/conorluddy/ios-simulator-skill)：讓 Claude 操作 iOS Simulator，測試與除錯 iOS App。（外部 Skill）
- [jules](https://github.com/sanjay3290/ai-skills/tree/main/skills/jules)：把修 bug、補文件、寫測試等任務交給 Google Jules 非同步處理。（外部 Skill）
- **【新同步】** [lean-ctx](https://github.com/yvgude/lean-ctx)：為程式代理人提供上下文快取與壓縮，降低 token 用量。（外部 Skill）
- [move-code-quality-skill](https://github.com/1NickPappas/move-code-quality-skill)：依 Move Book 清單檢查 Move 套件的程式品質。（外部 Skill）
- **【新同步】** [OpenWeb](https://github.com/openweb-org/openweb)：以網站自身 API 存取頁面資料，並自動處理登入與簽章。（外部 Skill）
- **【新同步】** [overkill](https://github.com/santiago-vargas-de-kruijf/claude-overkill)：針對目前方案提出更進階的替代架構、演算法與工具，並標示複雜度。（外部 Skill）
- [Playwright Browser Automation](https://github.com/lackeyjb/playwright-skill)：用 Playwright 自動操作瀏覽器，測試與驗證網頁。（外部 Skill）
- [prompt-engineering](https://github.com/NeoLabHQ/context-engineering-kit/tree/master/plugins/customaize-agent/skills/prompt-engineering)：整理常用提示工程技巧與 Anthropic 實務建議。（外部 Skill）
- [pypict-claude-skill](https://github.com/omkamal/pypict-claude-skill)：用 PICT 成對組合測試設計較精簡的測試案例。（外部 Skill）
- [reddit-fetch](https://github.com/ykdojo/claude-code-tips/tree/main/skills/reddit-fetch)：在一般抓取被擋時，改透過 Gemini CLI 取得 Reddit 內容。（外部 Skill）
- **【新同步】** [Septim Agents Pack](https://septimlabs.com/tools/agents)：10 個具名 Claude Code 子代理人，分工規劃、品牌、財務、法務與研究。（外部 Skill）
- [software-architecture](https://github.com/NeoLabHQ/context-engineering-kit/tree/master/plugins/ddd/skills/software-architecture)：套用 Clean Architecture、SOLID 等軟體設計原則。（外部 Skill）
- [subagent-driven-development](https://github.com/NeoLabHQ/context-engineering-kit/tree/master/plugins/sadd/skills/subagent-driven-development)：把任務拆給獨立子代理人，並在迭代間插入程式審查。（外部 Skill）
- [test-driven-development](https://github.com/obra/superpowers/tree/main/skills/test-driven-development)：實作功能或修 bug 前，先寫測試再寫程式。（外部 Skill）
- [using-git-worktrees](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/)：建立隔離的 git worktree，並做目錄選擇與安全檢查。（外部 Skill）
- [aws-skills](https://github.com/zxkane/aws-skills)：AWS 開發指引，涵蓋 CDK、成本優化與無伺服器架構。（外部 Skill）
- [git-pushing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/git-pushing)：自動化 git 操作與儲存庫互動。（外部 Skill）
- [review-implementing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/review-implementing)：評估實作計畫是否符合規格。（外部 Skill）
- [test-fixing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/test-fixing)：找出失敗測試並提出修補建議。（外部 Skill）

### 研究與商業分析

- [lead-research-assistant](./lead-research-assistant/)：分析產品與目標客群，找出並篩選潛在客戶，並給出聯繫策略。
- [meeting-insights-analyzer](./meeting-insights-analyzer/)：分析會議逐字稿，找出發言比例、口頭禪、衝突迴避與領導風格。
- [CSV Data Summarizer](https://github.com/coffeefuelbump/csv-data-summarizer-claude-skill)：自動分析 CSV，產出洞察與視覺化，不必先寫提示。（外部 Skill）
- [deep-research](https://github.com/sanjay3290/ai-skills/tree/main/skills/deep-research)：用 Gemini Deep Research 做多步驟市場、競品與文獻研究。（外部 Skill）
- [postgres](https://github.com/sanjay3290/ai-skills/tree/main/skills/postgres)：以唯讀方式安全查詢 PostgreSQL，並支援多連線。（外部 Skill）
- **【新同步】** [recursive-research](https://github.com/Anjos2/recursive-research)：跨領域做可中斷續跑的深度遞迴研究，並為來源分級。（外部 Skill）
- [root-cause-tracing](https://github.com/obra/superpowers/tree/main/skills/root-cause-tracing)：從深層錯誤往回追溯最初觸發原因。（外部 Skill）
- [family-history-research](https://github.com/emaynard/claude-family-history-research-skill)：協助規劃家族史與族譜研究。（外部 Skill）

### 生活與效率工具

- [file-organizer](./file-organizer/)：依內容理解檔案、找出重複項目，並建議更清楚的資料夾結構。
- [invoice-organizer](./invoice-organizer/)：讀取發票與收據、抽出關鍵資訊、重新命名並分類，方便報稅。
- [raffle-winner-picker](./raffle-winner-picker/)：從名單、試算表或 Google Sheets 公平抽出抽獎得主。
- [tailored-resume-generator](./tailored-resume-generator/)：依職缺描述改寫履歷，凸顯相關經歷與成果。
- [kaizen](https://github.com/NeoLabHQ/context-engineering-kit/tree/master/plugins/kaizen/skills/kaizen)：用改善與精實方法，持續檢討流程與工作方式。（外部 Skill）
- [n8n-skills](https://github.com/haunchen/n8n-skills)：讓 AI 理解並操作 n8n 自動化工作流程。（外部 Skill）
- **【新同步】** [solo-skills](https://github.com/rockscy/solo-skills)：給獨立開發者與一人公司的雙語 Skill，涵蓋上線推文、客戶信與決策框架。（外部 Skill）
- [ship-learn-next](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/ship-learn-next)：依回饋循環，決定下一步要做什麼或學什麼。（外部 Skill）
- [tapestry](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/tapestry)：把相關文件互相連結並摘要成知識網絡。（外部 Skill）
- [google-workspace-skills](https://github.com/sanjay3290/ai-skills/tree/main/skills)：整合 Gmail、日曆、Chat、Docs、Sheets、Slides 與 Drive。（外部 Skill）
- **【新同步】** [mercury-mcp](https://www.teamoffsite.ai/proton/docs/skill)：Mercury（Proton）MCP 速查，用於代理人之間傳訊、建任務與排程。（外部 Skill）
- [outline](https://github.com/sanjay3290/ai-skills/tree/main/skills/outline)：搜尋、閱讀、建立與管理 Outline wiki 文件。（外部 Skill）

### Skill 開發與連接器

- [skill-creator](./skill-creator/)：指導如何撰寫有效的 Claude Skill，包含結構、說明與工具整合。
- [skill-share](./skill-share/)：建立新 Skill，並透過 Rube 自動分享到 Slack，方便團隊取用。
- [template-skill](./template-skill/)：空白 Skill 範本，方便複製後改成自己的技能。
- [mcp-builder](./mcp-builder/)：指導用 Python 或 TypeScript 打造高品質 MCP 伺服器。
- [connect](./connect/)：讓 Claude 真正連上 Gmail、Slack、GitHub、Notion 等服務並執行動作。
- [connect-apps](./connect-apps/)：連接外部 App 的 Skill，用來寄信、開 issue、發訊息或更新資料。
- [connect-apps-plugin](./connect-apps-plugin/)：Claude Code 外掛，安裝後可完成 Composio 連線設定並操作大量 App。
- [Skill Seekers](https://github.com/yusufkaraaslan/Skill_Seekers)：把文件網站快速轉成 Claude Skill。（外部 Skill）
- **【新同步】** [composio-skills](./composio-skills/)：本次新同步的 Composio 應用自動化技能庫，詳見下方分類。

### 資安與系統

- [computer-forensics](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/computer-forensics-skills/skills/computer-forensics)：數位鑑識分析與調查技巧。（外部 Skill）
- [file-deletion](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/computer-forensics-skills/skills/file-deletion)：安全刪檔與資料清除方法。（外部 Skill）
- [metadata-extraction](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/computer-forensics-skills/skills/metadata-extraction)：擷取並分析檔案中繼資料，供鑑識使用。（外部 Skill）
- [threat-hunting-with-sigma-rules](https://github.com/jthack/threat-hunting-with-sigma-rules-skill)：用 Sigma 偵測規則做威脅狩獵與事件分析。（外部 Skill）

### 輔助科技

- **【新同步】** [ASD-AuDHD-PAI-Skills](https://github.com/emory/ASD-AuDHD-PAI-Skills)：協助重新框定請求或決策，降低需求迴避與啟動困難。（外部 Skill）

### Composio 應用自動化

以下 Skill 全部位於 [`composio-skills/`](./composio-skills/)，透過 Composio／Rube MCP 操作對應服務。使用前通常需要先完成 Composio 連線。資料夾名稱若同時出現連字號與底線版本，代表上游保留了兩份相近技能。

#### CRM 與業務開發

- **【新同步】** [aeroleads-automation](./composio-skills/aeroleads-automation/)：透過 Composio／Rube MCP 自動化 Aeroleads 的日常操作。
- **【新同步】** [affinity-automation](./composio-skills/affinity-automation/)：透過 Composio／Rube MCP 自動化 Affinity 的日常操作。
- **【新同步】** [agencyzoom-automation](./composio-skills/agencyzoom-automation/)：透過 Composio／Rube MCP 自動化 Agencyzoom 的日常操作。
- **【新同步】** [apollo-automation](./composio-skills/apollo-automation/)：用 Apollo.io 搜尋公司與聯絡人、補齊潛在客戶資料並建立開發名單。
- **【新同步】** [attio-automation](./composio-skills/attio-automation/)：操作 Attio CRM：搜尋紀錄、篩選聯絡人與公司、管理筆記與屬性。
- **【新同步】** [autobound-automation](./composio-skills/autobound-automation/)：透過 Composio／Rube MCP 自動化 Autobound 的日常操作。
- **【新同步】** [capsule-crm-automation](./composio-skills/capsule-crm-automation/)：操作 Capsule CRM：聯絡人、篩選查詢、任務、專案與組織。
- **【新同步】** [capsule_crm-automation](./composio-skills/capsule_crm-automation/)：透過 Composio／Rube MCP 自動化 Capsule CRM 的日常操作。
- **【新同步】** [centralstationcrm-automation](./composio-skills/centralstationcrm-automation/)：透過 Composio／Rube MCP 自動化 Centralstationcrm 的日常操作。
- **【新同步】** [crustdata-automation](./composio-skills/crustdata-automation/)：透過 Composio／Rube MCP 自動化 Crustdata 的日常操作。
- **【新同步】** [datagma-automation](./composio-skills/datagma-automation/)：透過 Composio／Rube MCP 自動化 Datagma 的日常操作。
- **【新同步】** [dropcontact-automation](./composio-skills/dropcontact-automation/)：透過 Composio／Rube MCP 自動化 Dropcontact 的日常操作。
- **【新同步】** [dynamics365-automation](./composio-skills/dynamics365-automation/)：操作 Dynamics 365 CRM：聯絡人、帳戶、潛在客戶、商機、訂單、發票與案件。
- **【新同步】** [espocrm-automation](./composio-skills/espocrm-automation/)：透過 Composio／Rube MCP 自動化 Espocrm 的日常操作。
- **【新同步】** [fireberry-automation](./composio-skills/fireberry-automation/)：透過 Composio／Rube MCP 自動化 Fireberry 的日常操作。
- **【新同步】** [firmao-automation](./composio-skills/firmao-automation/)：透過 Composio／Rube MCP 自動化 Firmao 的日常操作。
- **【新同步】** [folk-automation](./composio-skills/folk-automation/)：透過 Composio／Rube MCP 自動化 Folk 的日常操作。
- **【新同步】** [forcemanager-automation](./composio-skills/forcemanager-automation/)：透過 Composio／Rube MCP 自動化 Forcemanager 的日常操作。
- **【新同步】** [fullenrich-automation](./composio-skills/fullenrich-automation/)：透過 Composio／Rube MCP 自動化 Fullenrich 的日常操作。
- **【新同步】** [googleads-automation](./composio-skills/googleads-automation/)：透過 Composio／Rube MCP 自動化 Google Ads analytics 的日常操作。
- **【新同步】** [helloleads-automation](./composio-skills/helloleads-automation/)：透過 Composio／Rube MCP 自動化 Helloleads 的日常操作。
- **【新同步】** [heyreach-automation](./composio-skills/heyreach-automation/)：透過 Composio／Rube MCP 自動化 Heyreach 的日常操作。
- **【新同步】** [highlevel-automation](./composio-skills/highlevel-automation/)：透過 Composio／Rube MCP 自動化 Highlevel 的日常操作。
- **【新同步】** [hunter-automation](./composio-skills/hunter-automation/)：用 Hunter.io 搜尋網域信箱、查找聯絡人、驗證郵件並管理名單。
- **【新同步】** [icypeas-automation](./composio-skills/icypeas-automation/)：透過 Composio／Rube MCP 自動化 Icypeas 的日常操作。
- **【新同步】** [instantly-automation](./composio-skills/instantly-automation/)：操作 Instantly 開發信：活動、寄件帳號、名單匯入與成效分析。
- **【新同步】** [keap-automation](./composio-skills/keap-automation/)：透過 Composio／Rube MCP 自動化 Keap 的日常操作。
- **【新同步】** [kommo-automation](./composio-skills/kommo-automation/)：操作 Kommo CRM：潛在客戶、銷售管道、任務與自訂欄位。
- **【新同步】** [leadfeeder-automation](./composio-skills/leadfeeder-automation/)：透過 Composio／Rube MCP 自動化 Leadfeeder 的日常操作。
- **【新同步】** [leadoku-automation](./composio-skills/leadoku-automation/)：透過 Composio／Rube MCP 自動化 Leadoku 的日常操作。
- **【新同步】** [lemlist-automation](./composio-skills/lemlist-automation/)：操作 Lemlist 多通路開發：活動、名單、個人化變數與退訂。
- **【新同步】** [nocrm-io-automation](./composio-skills/nocrm-io-automation/)：透過 Composio／Rube MCP 自動化 Nocrm IO 的日常操作。
- **【新同步】** [peopledatalabs-automation](./composio-skills/peopledatalabs-automation/)：透過 Composio／Rube MCP 自動化 Peopledatalabs 的日常操作。
- **【新同步】** [persistiq-automation](./composio-skills/persistiq-automation/)：透過 Composio／Rube MCP 自動化 Persistiq 的日常操作。
- **【新同步】** [pipeline-crm-automation](./composio-skills/pipeline-crm-automation/)：透過 Composio／Rube MCP 自動化 Pipeline CRM 的日常操作。
- **【新同步】** [reply-automation](./composio-skills/reply-automation/)：透過 Composio／Rube MCP 自動化 Reply 的日常操作。
- **【新同步】** [reply-io-automation](./composio-skills/reply-io-automation/)：透過 Composio／Rube MCP 自動化 Reply IO 的日常操作。
- **【新同步】** [salesforce-marketing-cloud-automation](./composio-skills/salesforce-marketing-cloud-automation/)：透過 Composio／Rube MCP 自動化 Salesforce Marketing Cloud 的日常操作。
- **【新同步】** [salesforce-service-cloud-automation](./composio-skills/salesforce-service-cloud-automation/)：透過 Composio／Rube MCP 自動化 Salesforce Service Cloud 的日常操作。
- **【新同步】** [salesmate-automation](./composio-skills/salesmate-automation/)：透過 Composio／Rube MCP 自動化 Salesmate 的日常操作。
- **【新同步】** [simla-com-automation](./composio-skills/simla-com-automation/)：透過 Composio／Rube MCP 自動化 Simla Com 的日常操作。
- **【新同步】** [tomba-automation](./composio-skills/tomba-automation/)：透過 Composio／Rube MCP 自動化 Tomba 的日常操作。
- **【新同步】** [woodpecker-co-automation](./composio-skills/woodpecker-co-automation/)：透過 Composio／Rube MCP 自動化 Woodpecker co 的日常操作。
- **【新同步】** [zoho-bigin-automation](./composio-skills/zoho-bigin-automation/)：透過 Composio／Rube MCP 自動化 Zoho Bigin 的日常操作。
- **【新同步】** [zoho_bigin-automation](./composio-skills/zoho_bigin-automation/)：透過 Composio／Rube MCP 自動化 Zoho Bigin 的日常操作。
- **【新同步】** [zoominfo-automation](./composio-skills/zoominfo-automation/)：透過 Composio／Rube MCP 自動化 Zoominfo 的日常操作。

#### 專案與任務管理

- **【新同步】** [accelo-automation](./composio-skills/accelo-automation/)：透過 Composio／Rube MCP 自動化 Accelo 的日常操作。
- **【新同步】** [aero-workflow-automation](./composio-skills/aero-workflow-automation/)：透過 Composio／Rube MCP 自動化 Aero Workflow 的日常操作。
- **【新同步】** [agiled-automation](./composio-skills/agiled-automation/)：透過 Composio／Rube MCP 自動化 Agiled 的日常操作。
- **【新同步】** [baserow-automation](./composio-skills/baserow-automation/)：透過 Composio／Rube MCP 自動化 Baserow 的日常操作。
- **【新同步】** [canny-automation](./composio-skills/canny-automation/)：透過 Composio／Rube MCP 自動化 Canny 的日常操作。
- **【新同步】** [codacy-automation](./composio-skills/codacy-automation/)：透過 Composio／Rube MCP 自動化 Codacy 的日常操作。
- **【新同步】** [connecteam-automation](./composio-skills/connecteam-automation/)：透過 Composio／Rube MCP 自動化 Connecteam 的日常操作。
- **【新同步】** [drip-jobs-automation](./composio-skills/drip-jobs-automation/)：透過 Composio／Rube MCP 自動化 Drip Jobs 的日常操作。
- **【新同步】** [fibery-automation](./composio-skills/fibery-automation/)：透過 Composio／Rube MCP 自動化 Fibery 的日常操作。
- **【新同步】** [grist-automation](./composio-skills/grist-automation/)：透過 Composio／Rube MCP 自動化 Grist 的日常操作。
- **【新同步】** [honeyhive-automation](./composio-skills/honeyhive-automation/)：透過 Composio／Rube MCP 自動化 Honeyhive 的日常操作。
- **【新同步】** [jobnimbus-automation](./composio-skills/jobnimbus-automation/)：透過 Composio／Rube MCP 自動化 Jobnimbus 的日常操作。
- **【新同步】** [leiga-automation](./composio-skills/leiga-automation/)：透過 Composio／Rube MCP 自動化 Leiga 的日常操作。
- **【新同步】** [maintainx-automation](./composio-skills/maintainx-automation/)：透過 Composio／Rube MCP 自動化 Maintainx 的日常操作。
- **【新同步】** [moco-automation](./composio-skills/moco-automation/)：透過 Composio／Rube MCP 自動化 Moco 的日常操作。
- **【新同步】** [ninox-automation](./composio-skills/ninox-automation/)：透過 Composio／Rube MCP 自動化 Ninox 的日常操作。
- **【新同步】** [onedesk-automation](./composio-skills/onedesk-automation/)：透過 Composio／Rube MCP 自動化 Onedesk 的日常操作。
- **【新同步】** [process-street-automation](./composio-skills/process-street-automation/)：透過 Composio／Rube MCP 自動化 Process Street 的日常操作。
- **【新同步】** [productboard-automation](./composio-skills/productboard-automation/)：管理 Productboard 產品功能、筆記、目標、元件與發布。
- **【新同步】** [productlane-automation](./composio-skills/productlane-automation/)：透過 Composio／Rube MCP 自動化 Productlane 的日常操作。
- **【新同步】** [project-bubble-automation](./composio-skills/project-bubble-automation/)：透過 Composio／Rube MCP 自動化 Project Bubble 的日常操作。
- **【新同步】** [ragic-automation](./composio-skills/ragic-automation/)：透過 Composio／Rube MCP 自動化 Ragic 的日常操作。
- **【新同步】** [rocketlane-automation](./composio-skills/rocketlane-automation/)：透過 Composio／Rube MCP 自動化 Rocketlane 的日常操作。
- **【新同步】** [shortcut-automation](./composio-skills/shortcut-automation/)：操作 Shortcut 專案：建立故事、管理任務、史詩與工作流程。
- **【新同步】** [streamtime-automation](./composio-skills/streamtime-automation/)：透過 Composio／Rube MCP 自動化 Streamtime 的日常操作。
- **【新同步】** [teamcamp-automation](./composio-skills/teamcamp-automation/)：透過 Composio／Rube MCP 自動化 Teamcamp 的日常操作。
- **【新同步】** [workiom-automation](./composio-skills/workiom-automation/)：透過 Composio／Rube MCP 自動化 Workiom 的日常操作。

#### 溝通、郵件與客服

- **【新同步】** [-2chat-automation](./composio-skills/-2chat-automation/)：透過 Composio／Rube MCP 自動化 2chat 的日常操作。
- **【新同步】** [agent-mail-automation](./composio-skills/agent-mail-automation/)：透過 Composio／Rube MCP 自動化 Agent Mail 的日常操作。
- **【新同步】** [benchmark-email-automation](./composio-skills/benchmark-email-automation/)：透過 Composio／Rube MCP 自動化 Benchmark Email 的日常操作。
- **【新同步】** [bigmailer-automation](./composio-skills/bigmailer-automation/)：透過 Composio／Rube MCP 自動化 Bigmailer 的日常操作。
- **【新同步】** [callingly-automation](./composio-skills/callingly-automation/)：透過 Composio／Rube MCP 自動化 Callingly 的日常操作。
- **【新同步】** [callpage-automation](./composio-skills/callpage-automation/)：透過 Composio／Rube MCP 自動化 Callpage 的日常操作。
- **【新同步】** [chatbotkit-automation](./composio-skills/chatbotkit-automation/)：透過 Composio／Rube MCP 自動化 Chatbotkit 的日常操作。
- **【新同步】** [chatfai-automation](./composio-skills/chatfai-automation/)：透過 Composio／Rube MCP 自動化 Chatfai 的日常操作。
- **【新同步】** [chatwork-automation](./composio-skills/chatwork-automation/)：透過 Composio／Rube MCP 自動化 Chatwork 的日常操作。
- **【新同步】** [cloudflare-browser-rendering-automation](./composio-skills/cloudflare-browser-rendering-automation/)：透過 Composio／Rube MCP 自動化 Cloudflare Browser Rendering 的日常操作。
- **【新同步】** [customerio-automation](./composio-skills/customerio-automation/)：自動化 Customer.io 顧客經營：廣播觸發、訊息分析、分眾與電子報追蹤。
- **【新同步】** [dialmycalls-automation](./composio-skills/dialmycalls-automation/)：透過 Composio／Rube MCP 自動化 Dialmycalls 的日常操作。
- **【新同步】** [dialpad-automation](./composio-skills/dialpad-automation/)：透過 Composio／Rube MCP 自動化 Dialpad 的日常操作。
- **【新同步】** [discordbot-automation](./composio-skills/discordbot-automation/)：透過 Composio／Rube MCP 自動化 Discordbot 的日常操作。
- **【新同步】** [emailable-automation](./composio-skills/emailable-automation/)：透過 Composio／Rube MCP 自動化 Emailable 的日常操作。
- **【新同步】** [emaillistverify-automation](./composio-skills/emaillistverify-automation/)：透過 Composio／Rube MCP 自動化 Emaillistverify 的日常操作。
- **【新同步】** [emailoctopus-automation](./composio-skills/emailoctopus-automation/)：透過 Composio／Rube MCP 自動化 Emailoctopus 的日常操作。
- **【新同步】** [enginemailer-automation](./composio-skills/enginemailer-automation/)：透過 Composio／Rube MCP 自動化 Enginemailer 的日常操作。
- **【新同步】** [esputnik-automation](./composio-skills/esputnik-automation/)：透過 Composio／Rube MCP 自動化 Esputnik 的日常操作。
- **【新同步】** [findymail-automation](./composio-skills/findymail-automation/)：透過 Composio／Rube MCP 自動化 Findymail 的日常操作。
- **【新同步】** [fireflies-automation](./composio-skills/fireflies-automation/)：透過 Composio／Rube MCP 自動化 Fireflies 的日常操作。
- **【新同步】** [front-automation](./composio-skills/front-automation/)：透過 Composio／Rube MCP 自動化 Front 的日常操作。
- **【新同步】** [gleap-automation](./composio-skills/gleap-automation/)：透過 Composio／Rube MCP 自動化 Gleap 的日常操作。
- **【新同步】** [godial-automation](./composio-skills/godial-automation/)：透過 Composio／Rube MCP 自動化 Godial 的日常操作。
- **【新同步】** [gong-automation](./composio-skills/gong-automation/)：擷取 Gong 通話錄音、逐字稿、分析數據與發言統計。
- **【新同步】** [gorgias-automation](./composio-skills/gorgias-automation/)：處理 Gorgias 電商客服：工單、顧客、標籤與團隊。
- **【新同步】** [helpwise-automation](./composio-skills/helpwise-automation/)：透過 Composio／Rube MCP 自動化 Helpwise 的日常操作。
- **【新同步】** [mailbluster-automation](./composio-skills/mailbluster-automation/)：透過 Composio／Rube MCP 自動化 Mailbluster 的日常操作。
- **【新同步】** [mailboxlayer-automation](./composio-skills/mailboxlayer-automation/)：透過 Composio／Rube MCP 自動化 Mailboxlayer 的日常操作。
- **【新同步】** [mailcheck-automation](./composio-skills/mailcheck-automation/)：透過 Composio／Rube MCP 自動化 Mailcheck 的日常操作。
- **【新同步】** [mailcoach-automation](./composio-skills/mailcoach-automation/)：透過 Composio／Rube MCP 自動化 Mailcoach 的日常操作。
- **【新同步】** [mailerlite-automation](./composio-skills/mailerlite-automation/)：操作 MailerLite 電子報：訂閱者、活動分析、分組與帳戶監控。
- **【新同步】** [mailersend-automation](./composio-skills/mailersend-automation/)：透過 Composio／Rube MCP 自動化 Mailersend 的日常操作。
- **【新同步】** [mails-so-automation](./composio-skills/mails-so-automation/)：透過 Composio／Rube MCP 自動化 Mails So 的日常操作。
- **【新同步】** [mailsoftly-automation](./composio-skills/mailsoftly-automation/)：透過 Composio／Rube MCP 自動化 Mailsoftly 的日常操作。
- **【新同步】** [many-chat-automation](./composio-skills/many-chat-automation/)：透過 Composio／Rube MCP 自動化 ManyChat 的日常操作。
- **【新同步】** [many_chat-automation](./composio-skills/many_chat-automation/)：透過 Composio／Rube MCP 自動化 ManyChat 的日常操作。
- **【新同步】** [missive-automation](./composio-skills/missive-automation/)：透過 Composio／Rube MCP 自動化 Missive 的日常操作。
- **【新同步】** [mocean-automation](./composio-skills/mocean-automation/)：透過 Composio／Rube MCP 自動化 Mocean 的日常操作。
- **【新同步】** [moosend-automation](./composio-skills/moosend-automation/)：透過 Composio／Rube MCP 自動化 Moosend 的日常操作。
- **【新同步】** [msg91-automation](./composio-skills/msg91-automation/)：透過 Composio／Rube MCP 自動化 Msg91 的日常操作。
- **【新同步】** [onesignal-rest-api-automation](./composio-skills/onesignal-rest-api-automation/)：透過 Composio／Rube MCP 自動化 OneSignal 的日常操作。
- **【新同步】** [onesignal-user-auth-automation](./composio-skills/onesignal-user-auth-automation/)：透過 Composio／Rube MCP 自動化 Onesignal User Auth 的日常操作。
- **【新同步】** [onesignal_rest_api-automation](./composio-skills/onesignal_rest_api-automation/)：透過 Composio／Rube MCP 自動化 OneSignal 的日常操作。
- **【新同步】** [plain-automation](./composio-skills/plain-automation/)：透過 Composio／Rube MCP 自動化 Plain 的日常操作。
- **【新同步】** [proxiedmail-automation](./composio-skills/proxiedmail-automation/)：透過 Composio／Rube MCP 自動化 Proxiedmail 的日常操作。
- **【新同步】** [pushbullet-automation](./composio-skills/pushbullet-automation/)：透過 Composio／Rube MCP 自動化 Pushbullet 的日常操作。
- **【新同步】** [pushover-automation](./composio-skills/pushover-automation/)：透過 Composio／Rube MCP 自動化 Pushover 的日常操作。
- **【新同步】** [re-amaze-automation](./composio-skills/re-amaze-automation/)：透過 Composio／Rube MCP 自動化 Re Amaze 的日常操作。
- **【新同步】** [resend-automation](./composio-skills/resend-automation/)：透過 Composio／Rube MCP 自動化 Resend 的日常操作。
- **【新同步】** [respond-io-automation](./composio-skills/respond-io-automation/)：透過 Composio／Rube MCP 自動化 Respond IO 的日常操作。
- **【新同步】** [revolt-automation](./composio-skills/revolt-automation/)：透過 Composio／Rube MCP 自動化 Revolt 的日常操作。
- **【新同步】** [ring-central-automation](./composio-skills/ring-central-automation/)：透過 Composio／Rube MCP 自動化 RingCentral 的日常操作。
- **【新同步】** [ring_central-automation](./composio-skills/ring_central-automation/)：透過 Composio／Rube MCP 自動化 RingCentral 的日常操作。
- **【新同步】** [sendbird-ai-chabot-automation](./composio-skills/sendbird-ai-chabot-automation/)：透過 Composio／Rube MCP 自動化 Sendbird AI Chabot 的日常操作。
- **【新同步】** [sendbird-automation](./composio-skills/sendbird-automation/)：透過 Composio／Rube MCP 自動化 Sendbird 的日常操作。
- **【新同步】** [sendfox-automation](./composio-skills/sendfox-automation/)：透過 Composio／Rube MCP 自動化 Sendfox 的日常操作。
- **【新同步】** [sendlane-automation](./composio-skills/sendlane-automation/)：透過 Composio／Rube MCP 自動化 Sendlane 的日常操作。
- **【新同步】** [sendloop-automation](./composio-skills/sendloop-automation/)：透過 Composio／Rube MCP 自動化 Sendloop 的日常操作。
- **【新同步】** [sendspark-automation](./composio-skills/sendspark-automation/)：透過 Composio／Rube MCP 自動化 Sendspark 的日常操作。
- **【新同步】** [slackbot-automation](./composio-skills/slackbot-automation/)：透過 Composio／Rube MCP 自動化 Slackbot 的日常操作。
- **【新同步】** [sms-alert-automation](./composio-skills/sms-alert-automation/)：透過 Composio／Rube MCP 自動化 SMS Alert 的日常操作。
- **【新同步】** [smtp2go-automation](./composio-skills/smtp2go-automation/)：透過 Composio／Rube MCP 自動化 Smtp2go 的日常操作。
- **【新同步】** [spoki-automation](./composio-skills/spoki-automation/)：透過 Composio／Rube MCP 自動化 Spoki 的日常操作。
- **【新同步】** [superchat-automation](./composio-skills/superchat-automation/)：透過 Composio／Rube MCP 自動化 Superchat 的日常操作。
- **【新同步】** [supportbee-automation](./composio-skills/supportbee-automation/)：透過 Composio／Rube MCP 自動化 Supportbee 的日常操作。
- **【新同步】** [supportivekoala-automation](./composio-skills/supportivekoala-automation/)：透過 Composio／Rube MCP 自動化 Supportivekoala 的日常操作。
- **【新同步】** [telnyx-automation](./composio-skills/telnyx-automation/)：透過 Composio／Rube MCP 自動化 Telnyx 的日常操作。
- **【新同步】** [text-to-pdf-automation](./composio-skills/text-to-pdf-automation/)：透過 Composio／Rube MCP 自動化 Text To PDF 的日常操作。
- **【新同步】** [textit-automation](./composio-skills/textit-automation/)：透過 Composio／Rube MCP 自動化 Textit 的日常操作。
- **【新同步】** [userlist-automation](./composio-skills/userlist-automation/)：透過 Composio／Rube MCP 自動化 Userlist 的日常操作。
- **【新同步】** [verifiedemail-automation](./composio-skills/verifiedemail-automation/)：透過 Composio／Rube MCP 自動化 Verifiedemail 的日常操作。
- **【新同步】** [vero-automation](./composio-skills/vero-automation/)：透過 Composio／Rube MCP 自動化 Vero 的日常操作。
- **【新同步】** [waboxapp-automation](./composio-skills/waboxapp-automation/)：透過 Composio／Rube MCP 自動化 Waboxapp 的日常操作。
- **【新同步】** [wati-automation](./composio-skills/wati-automation/)：透過 Composio／Rube MCP 自動化 Wati 的日常操作。
- **【新同步】** [webex-automation](./composio-skills/webex-automation/)：操作 Cisco Webex 訊息、聊天室、團隊、webhook 與成員。
- **【新同步】** [whautomate-automation](./composio-skills/whautomate-automation/)：透過 Composio／Rube MCP 自動化 Whautomate 的日常操作。
- **【新同步】** [zoho-mail-automation](./composio-skills/zoho-mail-automation/)：透過 Composio／Rube MCP 自動化 Zoho Mail 的日常操作。
- **【新同步】** [zoho_mail-automation](./composio-skills/zoho_mail-automation/)：透過 Composio／Rube MCP 自動化 Zoho Mail 的日常操作。

#### 開發、雲端與維運

- **【新同步】** [appcircle-automation](./composio-skills/appcircle-automation/)：透過 Composio／Rube MCP 自動化 Appcircle 的日常操作。
- **【新同步】** [appveyor-automation](./composio-skills/appveyor-automation/)：透過 Composio／Rube MCP 自動化 Appveyor 的日常操作。
- **【新同步】** [atlassian-automation](./composio-skills/atlassian-automation/)：透過 Composio／Rube MCP 自動化 Atlassian 的日常操作。
- **【新同步】** [auth0-automation](./composio-skills/auth0-automation/)：透過 Composio／Rube MCP 自動化 Auth0 的日常操作。
- **【新同步】** [backendless-automation](./composio-skills/backendless-automation/)：透過 Composio／Rube MCP 自動化 Backendless 的日常操作。
- **【新同步】** [better-stack-automation](./composio-skills/better-stack-automation/)：透過 Composio／Rube MCP 自動化 Better Stack 的日常操作。
- **【新同步】** [bugbug-automation](./composio-skills/bugbug-automation/)：透過 Composio／Rube MCP 自動化 Bugbug 的日常操作。
- **【新同步】** [bugherd-automation](./composio-skills/bugherd-automation/)：透過 Composio／Rube MCP 自動化 Bugherd 的日常操作。
- **【新同步】** [bugsnag-automation](./composio-skills/bugsnag-automation/)：透過 Composio／Rube MCP 自動化 Bugsnag 的日常操作。
- **【新同步】** [buildkite-automation](./composio-skills/buildkite-automation/)：透過 Composio／Rube MCP 自動化 Buildkite 的日常操作。
- **【新同步】** [bunnycdn-automation](./composio-skills/bunnycdn-automation/)：透過 Composio／Rube MCP 自動化 Bunnycdn 的日常操作。
- **【新同步】** [cloudflare-api-key-automation](./composio-skills/cloudflare-api-key-automation/)：透過 Composio／Rube MCP 自動化 Cloudflare API 的日常操作。
- **【新同步】** [cloudflare-automation](./composio-skills/cloudflare-automation/)：透過 Composio／Rube MCP 自動化 Cloudflare 的日常操作。
- **【新同步】** [cloudinary-automation](./composio-skills/cloudinary-automation/)：管理 Cloudinary 媒體：資料夾、上傳預設、素材查詢、轉檔與用量。
- **【新同步】** [codeinterpreter-automation](./composio-skills/codeinterpreter-automation/)：透過 Composio／Rube MCP 自動化 Codeinterpreter 的日常操作。
- **【新同步】** [composio-automation](./composio-skills/composio-automation/)：透過 Composio／Rube MCP 自動化 Composio 的日常操作。
- **【新同步】** [composio-search-automation](./composio-skills/composio-search-automation/)：透過 Composio／Rube MCP 自動化 Composio Search 的日常操作。
- **【新同步】** [digital-ocean-automation](./composio-skills/digital-ocean-automation/)：透過 Composio／Rube MCP 自動化 DigitalOcean 的日常操作。
- **【新同步】** [docker-hub-automation](./composio-skills/docker-hub-automation/)：管理 Docker Hub 組織、儲存庫、團隊、成員與 webhook。
- **【新同步】** [docker_hub-automation](./composio-skills/docker_hub-automation/)：透過 Composio／Rube MCP 自動化 Docker Hub 的日常操作。
- **【新同步】** [entelligence-automation](./composio-skills/entelligence-automation/)：透過 Composio／Rube MCP 自動化 Entelligence 的日常操作。
- **【新同步】** [fluxguard-automation](./composio-skills/fluxguard-automation/)：透過 Composio／Rube MCP 自動化 Fluxguard 的日常操作。
- **【新同步】** [globalping-automation](./composio-skills/globalping-automation/)：透過 Composio／Rube MCP 自動化 Globalping 的日常操作。
- **【新同步】** [grafbase-automation](./composio-skills/grafbase-automation/)：透過 Composio／Rube MCP 自動化 Grafbase 的日常操作。
- **【新同步】** [honeybadger-automation](./composio-skills/honeybadger-automation/)：透過 Composio／Rube MCP 自動化 Honeybadger 的日常操作。
- **【新同步】** [imagekit-io-automation](./composio-skills/imagekit-io-automation/)：透過 Composio／Rube MCP 自動化 Imagekit IO 的日常操作。
- **【新同步】** [imgix-automation](./composio-skills/imgix-automation/)：透過 Composio／Rube MCP 自動化 Imgix 的日常操作。
- **【新同步】** [jigsawstack-automation](./composio-skills/jigsawstack-automation/)：透過 Composio／Rube MCP 自動化 Jigsawstack 的日常操作。
- **【新同步】** [launch-darkly-automation](./composio-skills/launch-darkly-automation/)：管理 LaunchDarkly 功能旗標、專案、環境與觸發流程。
- **【新同步】** [launch_darkly-automation](./composio-skills/launch_darkly-automation/)：透過 Composio／Rube MCP 自動化 LaunchDarkly 的日常操作。
- **【新同步】** [mezmo-automation](./composio-skills/mezmo-automation/)：透過 Composio／Rube MCP 自動化 Mezmo 的日常操作。
- **【新同步】** [microsoft-tenant-automation](./composio-skills/microsoft-tenant-automation/)：透過 Composio／Rube MCP 自動化 Microsoft Tenant 的日常操作。
- **【新同步】** [neon-automation](./composio-skills/neon-automation/)：管理 Neon 無伺服器 Postgres：專案、分支、資料庫、角色與連線。
- **【新同步】** [new-relic-automation](./composio-skills/new-relic-automation/)：管理 New Relic 警報政策、通知管道，並監控應用程式。
- **【新同步】** [new_relic-automation](./composio-skills/new_relic-automation/)：透過 Composio／Rube MCP 自動化 New Relic 的日常操作。
- **【新同步】** [ngrok-automation](./composio-skills/ngrok-automation/)：透過 Composio／Rube MCP 自動化 Ngrok 的日常操作。
- **【新同步】** [npm-automation](./composio-skills/npm-automation/)：透過 Composio／Rube MCP 自動化 NPM 的日常操作。
- **【新同步】** [pilvio-automation](./composio-skills/pilvio-automation/)：透過 Composio／Rube MCP 自動化 Pilvio 的日常操作。
- **【新同步】** [pingdom-automation](./composio-skills/pingdom-automation/)：透過 Composio／Rube MCP 自動化 Pingdom 的日常操作。
- **【新同步】** [prerender-automation](./composio-skills/prerender-automation/)：透過 Composio／Rube MCP 自動化 Prerender 的日常操作。
- **【新同步】** [prisma-automation](./composio-skills/prisma-automation/)：透過 Composio／Rube MCP 自動化 Prisma 的日常操作。
- **【新同步】** [renderform-automation](./composio-skills/renderform-automation/)：透過 Composio／Rube MCP 自動化 Renderform 的日常操作。
- **【新同步】** [rootly-automation](./composio-skills/rootly-automation/)：透過 Composio／Rube MCP 自動化 Rootly 的日常操作。
- **【新同步】** [snowflake-automation](./composio-skills/snowflake-automation/)：操作 Snowflake 資料倉儲：列出資料庫結構、執行 SQL 與管理工作流程。
- **【新同步】** [sourcegraph-automation](./composio-skills/sourcegraph-automation/)：透過 Composio／Rube MCP 自動化 Sourcegraph 的日常操作。
- **【新同步】** [statuscake-automation](./composio-skills/statuscake-automation/)：透過 Composio／Rube MCP 自動化 Statuscake 的日常操作。
- **【新同步】** [turso-automation](./composio-skills/turso-automation/)：透過 Composio／Rube MCP 自動化 Turso 的日常操作。
- **【新同步】** [updown-io-automation](./composio-skills/updown-io-automation/)：透過 Composio／Rube MCP 自動化 Updown IO 的日常操作。
- **【新同步】** [uploadcare-automation](./composio-skills/uploadcare-automation/)：管理 Uploadcare 檔案：列出、儲存、檢查、下載與分組。
- **【新同步】** [uptimerobot-automation](./composio-skills/uptimerobot-automation/)：透過 Composio／Rube MCP 自動化 Uptimerobot 的日常操作。
- **【新同步】** [v0-automation](./composio-skills/v0-automation/)：透過 Composio／Rube MCP 自動化 V0 的日常操作。
- **【新同步】** [wakatime-automation](./composio-skills/wakatime-automation/)：透過 Composio／Rube MCP 自動化 Wakatime 的日常操作。
- **【新同步】** [wiz-automation](./composio-skills/wiz-automation/)：透過 Composio／Rube MCP 自動化 Wiz 的日常操作。
- **【新同步】** [worksnaps-automation](./composio-skills/worksnaps-automation/)：透過 Composio／Rube MCP 自動化 Worksnaps 的日常操作。

#### 資料、搜尋與 AI

- **【新同步】** [affinda-automation](./composio-skills/affinda-automation/)：透過 Composio／Rube MCP 自動化 Affinda 的日常操作。
- **【新同步】** [agentql-automation](./composio-skills/agentql-automation/)：透過 Composio／Rube MCP 自動化 Agentql 的日常操作。
- **【新同步】** [agenty-automation](./composio-skills/agenty-automation/)：透過 Composio／Rube MCP 自動化 Agenty 的日常操作。
- **【新同步】** [ai-ml-api-automation](./composio-skills/ai-ml-api-automation/)：透過 Composio／Rube MCP 自動化 AI ML API 的日常操作。
- **【新同步】** [algolia-automation](./composio-skills/algolia-automation/)：透過 Composio／Rube MCP 自動化 Algolia 的日常操作。
- **【新同步】** [all-images-ai-automation](./composio-skills/all-images-ai-automation/)：透過 Composio／Rube MCP 自動化 All Images AI 的日常操作。
- **【新同步】** [alpha-vantage-automation](./composio-skills/alpha-vantage-automation/)：透過 Composio／Rube MCP 自動化 Alpha Vantage 的日常操作。
- **【新同步】** [alttext-ai-automation](./composio-skills/alttext-ai-automation/)：透過 Composio／Rube MCP 自動化 Alttext AI 的日常操作。
- **【新同步】** [amara-automation](./composio-skills/amara-automation/)：透過 Composio／Rube MCP 自動化 Amara 的日常操作。
- **【新同步】** [anchor-browser-automation](./composio-skills/anchor-browser-automation/)：透過 Composio／Rube MCP 自動化 Anchor Browser 的日常操作。
- **【新同步】** [anthropic-administrator-automation](./composio-skills/anthropic-administrator-automation/)：透過 Composio／Rube MCP 自動化 Anthropic Admin 的日常操作。
- **【新同步】** [anthropic_administrator-automation](./composio-skills/anthropic_administrator-automation/)：透過 Composio／Rube MCP 自動化 Anthropic Admin 的日常操作。
- **【新同步】** [apify-automation](./composio-skills/apify-automation/)：用 Apify 執行爬蟲 Actor、管理資料集並取回擷取結果。
- **【新同步】** [apipie-ai-automation](./composio-skills/apipie-ai-automation/)：透過 Composio／Rube MCP 自動化 Apipie AI 的日常操作。
- **【新同步】** [appsflyer-automation](./composio-skills/appsflyer-automation/)：透過 Composio／Rube MCP 自動化 Appsflyer 的日常操作。
- **【新同步】** [astica-ai-automation](./composio-skills/astica-ai-automation/)：透過 Composio／Rube MCP 自動化 Astica AI 的日常操作。
- **【新同步】** [benzinga-automation](./composio-skills/benzinga-automation/)：透過 Composio／Rube MCP 自動化 Benzinga 的日常操作。
- **【新同步】** [bigml-automation](./composio-skills/bigml-automation/)：透過 Composio／Rube MCP 自動化 Bigml 的日常操作。
- **【新同步】** [bonsai-automation](./composio-skills/bonsai-automation/)：透過 Composio／Rube MCP 自動化 Bonsai 的日常操作。
- **【新同步】** [botbaba-automation](./composio-skills/botbaba-automation/)：透過 Composio／Rube MCP 自動化 Botbaba 的日常操作。
- **【新同步】** [botpress-automation](./composio-skills/botpress-automation/)：透過 Composio／Rube MCP 自動化 Botpress 的日常操作。
- **【新同步】** [botsonic-automation](./composio-skills/botsonic-automation/)：透過 Composio／Rube MCP 自動化 Botsonic 的日常操作。
- **【新同步】** [botstar-automation](./composio-skills/botstar-automation/)：透過 Composio／Rube MCP 自動化 Botstar 的日常操作。
- **【新同步】** [brightdata-automation](./composio-skills/brightdata-automation/)：透過 Composio／Rube MCP 自動化 Brightdata 的日常操作。
- **【新同步】** [browseai-automation](./composio-skills/browseai-automation/)：透過 Composio／Rube MCP 自動化 Browseai 的日常操作。
- **【新同步】** [browser-tool-automation](./composio-skills/browser-tool-automation/)：透過 Composio／Rube MCP 自動化 Browser Tool 的日常操作。
- **【新同步】** [browserbase-tool-automation](./composio-skills/browserbase-tool-automation/)：透過 Composio／Rube MCP 自動化 Browserbase Tool 的日常操作。
- **【新同步】** [browserhub-automation](./composio-skills/browserhub-automation/)：透過 Composio／Rube MCP 自動化 Browserhub 的日常操作。
- **【新同步】** [browserless-automation](./composio-skills/browserless-automation/)：透過 Composio／Rube MCP 自動化 Browserless 的日常操作。
- **【新同步】** [builtwith-automation](./composio-skills/builtwith-automation/)：透過 Composio／Rube MCP 自動化 Builtwith 的日常操作。
- **【新同步】** [castingwords-automation](./composio-skills/castingwords-automation/)：透過 Composio／Rube MCP 自動化 Castingwords 的日常操作。
- **【新同步】** [claid-ai-automation](./composio-skills/claid-ai-automation/)：透過 Composio／Rube MCP 自動化 Claid AI 的日常操作。
- **【新同步】** [coinmarketcal-automation](./composio-skills/coinmarketcal-automation/)：透過 Composio／Rube MCP 自動化 Coinmarketcal 的日常操作。
- **【新同步】** [coinmarketcap-automation](./composio-skills/coinmarketcap-automation/)：透過 Composio／Rube MCP 自動化 Coinmarketcap 的日常操作。
- **【新同步】** [convolo-ai-automation](./composio-skills/convolo-ai-automation/)：透過 Composio／Rube MCP 自動化 Convolo AI 的日常操作。
- **【新同步】** [customgpt-automation](./composio-skills/customgpt-automation/)：透過 Composio／Rube MCP 自動化 Customgpt 的日常操作。
- **【新同步】** [dailybot-automation](./composio-skills/dailybot-automation/)：透過 Composio／Rube MCP 自動化 Dailybot 的日常操作。
- **【新同步】** [datarobot-automation](./composio-skills/datarobot-automation/)：透過 Composio／Rube MCP 自動化 Datarobot 的日常操作。
- **【新同步】** [deepgram-automation](./composio-skills/deepgram-automation/)：透過 Composio／Rube MCP 自動化 Deepgram 的日常操作。
- **【新同步】** [dictionary-api-automation](./composio-skills/dictionary-api-automation/)：透過 Composio／Rube MCP 自動化 Dictionary API 的日常操作。
- **【新同步】** [diffbot-automation](./composio-skills/diffbot-automation/)：透過 Composio／Rube MCP 自動化 Diffbot 的日常操作。
- **【新同步】** [docsbot-ai-automation](./composio-skills/docsbot-ai-automation/)：透過 Composio／Rube MCP 自動化 Docsbot AI 的日常操作。
- **【新同步】** [elevenlabs-automation](./composio-skills/elevenlabs-automation/)：用 ElevenLabs 做文字轉語音：產生語音、瀏覽聲線、查看額度與歷史。
- **【新同步】** [enigma-automation](./composio-skills/enigma-automation/)：透過 Composio／Rube MCP 自動化 Enigma 的日常操作。
- **【新同步】** [eodhd-apis-automation](./composio-skills/eodhd-apis-automation/)：透過 Composio／Rube MCP 自動化 Eodhd Apis 的日常操作。
- **【新同步】** [exa-automation](./composio-skills/exa-automation/)：透過 Composio／Rube MCP 自動化 Exa 的日常操作。
- **【新同步】** [extracta-ai-automation](./composio-skills/extracta-ai-automation/)：透過 Composio／Rube MCP 自動化 Extracta AI 的日常操作。
- **【新同步】** [finage-automation](./composio-skills/finage-automation/)：透過 Composio／Rube MCP 自動化 Finage 的日常操作。
- **【新同步】** [firecrawl-automation](./composio-skills/firecrawl-automation/)：用 Firecrawl 爬取網頁、擷取結構化資料並繪製網站結構。
- **【新同步】** [flowiseai-automation](./composio-skills/flowiseai-automation/)：透過 Composio／Rube MCP 自動化 Flowiseai 的日常操作。
- **【新同步】** [gan-ai-automation](./composio-skills/gan-ai-automation/)：透過 Composio／Rube MCP 自動化 Gan AI 的日常操作。
- **【新同步】** [gemini-automation](./composio-skills/gemini-automation/)：透過 Composio／Rube MCP 自動化 Gemini 的日常操作。
- **【新同步】** [gender-api-automation](./composio-skills/gender-api-automation/)：透過 Composio／Rube MCP 自動化 Gender API 的日常操作。
- **【新同步】** [genderapi-io-automation](./composio-skills/genderapi-io-automation/)：透過 Composio／Rube MCP 自動化 Genderapi IO 的日常操作。
- **【新同步】** [genderize-automation](./composio-skills/genderize-automation/)：透過 Composio／Rube MCP 自動化 Genderize 的日常操作。
- **【新同步】** [geoapify-automation](./composio-skills/geoapify-automation/)：透過 Composio／Rube MCP 自動化 Geoapify 的日常操作。
- **【新同步】** [gist-automation](./composio-skills/gist-automation/)：透過 Composio／Rube MCP 自動化 Gist 的日常操作。
- **【新同步】** [gladia-automation](./composio-skills/gladia-automation/)：透過 Composio／Rube MCP 自動化 Gladia 的日常操作。
- **【新同步】** [googlebigquery-automation](./composio-skills/googlebigquery-automation/)：透過 Composio／Rube MCP 自動化 Google BigQuery 的日常操作。
- **【新同步】** [groqcloud-automation](./composio-skills/groqcloud-automation/)：呼叫 GroqCloud：模型推論、對話、音訊翻譯與語音管理。
- **【新同步】** [hackernews-automation](./composio-skills/hackernews-automation/)：透過 Composio／Rube MCP 自動化 Hackernews 的日常操作。
- **【新同步】** [happy-scribe-automation](./composio-skills/happy-scribe-automation/)：透過 Composio／Rube MCP 自動化 Happy Scribe 的日常操作。
- **【新同步】** [humanloop-automation](./composio-skills/humanloop-automation/)：透過 Composio／Rube MCP 自動化 Humanloop 的日常操作。
- **【新同步】** [hypeauditor-automation](./composio-skills/hypeauditor-automation/)：透過 Composio／Rube MCP 自動化 Hypeauditor 的日常操作。
- **【新同步】** [hyperbrowser-automation](./composio-skills/hyperbrowser-automation/)：透過 Composio／Rube MCP 自動化 Hyperbrowser 的日常操作。
- **【新同步】** [insighto-ai-automation](./composio-skills/insighto-ai-automation/)：透過 Composio／Rube MCP 自動化 Insighto AI 的日常操作。
- **【新同步】** [iqair-airvisual-automation](./composio-skills/iqair-airvisual-automation/)：透過 Composio／Rube MCP 自動化 Iqair Airvisual 的日常操作。
- **【新同步】** [kadoa-automation](./composio-skills/kadoa-automation/)：透過 Composio／Rube MCP 自動化 Kadoa 的日常操作。
- **【新同步】** [kaggle-automation](./composio-skills/kaggle-automation/)：透過 Composio／Rube MCP 自動化 Kaggle 的日常操作。
- **【新同步】** [keen-io-automation](./composio-skills/keen-io-automation/)：透過 Composio／Rube MCP 自動化 Keen IO 的日常操作。
- **【新同步】** [klipfolio-automation](./composio-skills/klipfolio-automation/)：透過 Composio／Rube MCP 自動化 Klipfolio 的日常操作。
- **【新同步】** [kontent-ai-automation](./composio-skills/kontent-ai-automation/)：透過 Composio／Rube MCP 自動化 Kontent AI 的日常操作。
- **【新同步】** [landbot-automation](./composio-skills/landbot-automation/)：透過 Composio／Rube MCP 自動化 Landbot 的日常操作。
- **【新同步】** [langbase-automation](./composio-skills/langbase-automation/)：透過 Composio／Rube MCP 自動化 Langbase 的日常操作。
- **【新同步】** [livesession-automation](./composio-skills/livesession-automation/)：透過 Composio／Rube MCP 自動化 Livesession 的日常操作。
- **【新同步】** [mem-automation](./composio-skills/mem-automation/)：透過 Composio／Rube MCP 自動化 Mem 的日常操作。
- **【新同步】** [mem0-automation](./composio-skills/mem0-automation/)：透過 Composio／Rube MCP 自動化 Mem0 的日常操作。
- **【新同步】** [metaphor-automation](./composio-skills/metaphor-automation/)：透過 Composio／Rube MCP 自動化 Metaphor 的日常操作。
- **【新同步】** [microsoft-clarity-automation](./composio-skills/microsoft-clarity-automation/)：匯出 Microsoft Clarity 熱圖、工作階段與參與度分析。
- **【新同步】** [microsoft_clarity-automation](./composio-skills/microsoft_clarity-automation/)：透過 Composio／Rube MCP 自動化 Microsoft Clarity 的日常操作。
- **【新同步】** [mistral-ai-automation](./composio-skills/mistral-ai-automation/)：操作 Mistral AI：檔案庫、微調、批次處理、OCR 與 RAG。
- **【新同步】** [mistral_ai-automation](./composio-skills/mistral_ai-automation/)：透過 Composio／Rube MCP 自動化 Mistral AI 的日常操作。
- **【新同步】** [nano-nets-automation](./composio-skills/nano-nets-automation/)：透過 Composio／Rube MCP 自動化 Nano Nets 的日常操作。
- **【新同步】** [nasdaq-automation](./composio-skills/nasdaq-automation/)：透過 Composio／Rube MCP 自動化 Nasdaq 的日常操作。
- **【新同步】** [neuronwriter-automation](./composio-skills/neuronwriter-automation/)：透過 Composio／Rube MCP 自動化 Neuronwriter 的日常操作。
- **【新同步】** [news-api-automation](./composio-skills/news-api-automation/)：透過 Composio／Rube MCP 自動化 News API 的日常操作。
- **【新同步】** [ocr-web-service-automation](./composio-skills/ocr-web-service-automation/)：透過 Composio／Rube MCP 自動化 OCR Web Service 的日常操作。
- **【新同步】** [ocrspace-automation](./composio-skills/ocrspace-automation/)：透過 Composio／Rube MCP 自動化 Ocrspace 的日常操作。
- **【新同步】** [openai-automation](./composio-skills/openai-automation/)：呼叫 OpenAI API：產生回覆、嵌入向量、圖片與模型列表。
- **【新同步】** [opengraph-io-automation](./composio-skills/opengraph-io-automation/)：透過 Composio／Rube MCP 自動化 Opengraph IO 的日常操作。
- **【新同步】** [openperplex-automation](./composio-skills/openperplex-automation/)：透過 Composio／Rube MCP 自動化 Openperplex 的日常操作。
- **【新同步】** [openrouter-automation](./composio-skills/openrouter-automation/)：透過 Composio／Rube MCP 自動化 Openrouter 的日常操作。
- **【新同步】** [parsehub-automation](./composio-skills/parsehub-automation/)：透過 Composio／Rube MCP 自動化 Parsehub 的日常操作。
- **【新同步】** [parsera-automation](./composio-skills/parsera-automation/)：透過 Composio／Rube MCP 自動化 Parsera 的日常操作。
- **【新同步】** [parseur-automation](./composio-skills/parseur-automation/)：透過 Composio／Rube MCP 自動化 Parseur 的日常操作。
- **【新同步】** [perplexityai-automation](./composio-skills/perplexityai-automation/)：透過 Composio／Rube MCP 自動化 Perplexityai 的日常操作。
- **【新同步】** [phantombuster-automation](./composio-skills/phantombuster-automation/)：用 PhantomBuster 做名單開發、網頁擷取與社群資料收集。
- **【新同步】** [polygon-automation](./composio-skills/polygon-automation/)：透過 Composio／Rube MCP 自動化 Polygon 的日常操作。
- **【新同步】** [polygon-io-automation](./composio-skills/polygon-io-automation/)：透過 Composio／Rube MCP 自動化 Polygon IO 的日常操作。
- **【新同步】** [recallai-automation](./composio-skills/recallai-automation/)：透過 Composio／Rube MCP 自動化 Recallai 的日常操作。
- **【新同步】** [replicate-automation](./composio-skills/replicate-automation/)：在 Replicate 執行模型預測、上傳檔案並查看版本與歷史。
- **【新同步】** [retellai-automation](./composio-skills/retellai-automation/)：透過 Composio／Rube MCP 自動化 Retellai 的日常操作。
- **【新同步】** [rev-ai-automation](./composio-skills/rev-ai-automation/)：透過 Composio／Rube MCP 自動化 Rev AI 的日常操作。
- **【新同步】** [scrape-do-automation](./composio-skills/scrape-do-automation/)：透過 Composio／Rube MCP 自動化 Scrape Do 的日常操作。
- **【新同步】** [scrapegraph-ai-automation](./composio-skills/scrapegraph-ai-automation/)：透過 Composio／Rube MCP 自動化 Scrapegraph AI 的日常操作。
- **【新同步】** [scrapfly-automation](./composio-skills/scrapfly-automation/)：透過 Composio／Rube MCP 自動化 Scrapfly 的日常操作。
- **【新同步】** [scrapingant-automation](./composio-skills/scrapingant-automation/)：透過 Composio／Rube MCP 自動化 Scrapingant 的日常操作。
- **【新同步】** [scrapingbee-automation](./composio-skills/scrapingbee-automation/)：透過 Composio／Rube MCP 自動化 Scrapingbee 的日常操作。
- **【新同步】** [segmetrics-automation](./composio-skills/segmetrics-automation/)：透過 Composio／Rube MCP 自動化 Segmetrics 的日常操作。
- **【新同步】** [semanticscholar-automation](./composio-skills/semanticscholar-automation/)：透過 Composio／Rube MCP 自動化 Semanticscholar 的日常操作。
- **【新同步】** [serpapi-automation](./composio-skills/serpapi-automation/)：透過 Composio／Rube MCP 自動化 Serpapi 的日常操作。
- **【新同步】** [serpdog-automation](./composio-skills/serpdog-automation/)：透過 Composio／Rube MCP 自動化 Serpdog 的日常操作。
- **【新同步】** [serply-automation](./composio-skills/serply-automation/)：透過 Composio／Rube MCP 自動化 Serply 的日常操作。
- **【新同步】** [similarweb-digitalrank-api-automation](./composio-skills/similarweb-digitalrank-api-automation/)：透過 Composio／Rube MCP 自動化 SimilarWeb 的日常操作。
- **【新同步】** [similarweb_digitalrank_api-automation](./composio-skills/similarweb_digitalrank_api-automation/)：透過 Composio／Rube MCP 自動化 SimilarWeb 的日常操作。
- **【新同步】** [sitespeakai-automation](./composio-skills/sitespeakai-automation/)：透過 Composio／Rube MCP 自動化 Sitespeakai 的日常操作。
- **【新同步】** [smartproxy-automation](./composio-skills/smartproxy-automation/)：透過 Composio／Rube MCP 自動化 Smartproxy 的日常操作。
- **【新同步】** [supadata-automation](./composio-skills/supadata-automation/)：透過 Composio／Rube MCP 自動化 Supadata 的日常操作。
- **【新同步】** [synthflow-ai-automation](./composio-skills/synthflow-ai-automation/)：透過 Composio／Rube MCP 自動化 Synthflow AI 的日常操作。
- **【新同步】** [taggun-automation](./composio-skills/taggun-automation/)：透過 Composio／Rube MCP 自動化 Taggun 的日常操作。
- **【新同步】** [tavily-automation](./composio-skills/tavily-automation/)：透過 Composio／Rube MCP 自動化 Tavily 的日常操作。
- **【新同步】** [textcortex-automation](./composio-skills/textcortex-automation/)：透過 Composio／Rube MCP 自動化 Textcortex 的日常操作。
- **【新同步】** [textrazor-automation](./composio-skills/textrazor-automation/)：透過 Composio／Rube MCP 自動化 Textrazor 的日常操作。
- **【新同步】** [timelinesai-automation](./composio-skills/timelinesai-automation/)：透過 Composio／Rube MCP 自動化 Timelinesai 的日常操作。
- **【新同步】** [tisane-automation](./composio-skills/tisane-automation/)：透過 Composio／Rube MCP 自動化 Tisane 的日常操作。
- **【新同步】** [token-metrics-automation](./composio-skills/token-metrics-automation/)：透過 Composio／Rube MCP 自動化 Token Metrics 的日常操作。
- **【新同步】** [turbot-pipes-automation](./composio-skills/turbot-pipes-automation/)：透過 Composio／Rube MCP 自動化 Turbot Pipes 的日常操作。
- **【新同步】** [twelve-data-automation](./composio-skills/twelve-data-automation/)：透過 Composio／Rube MCP 自動化 Twelve Data 的日常操作。
- **【新同步】** [typless-automation](./composio-skills/typless-automation/)：透過 Composio／Rube MCP 自動化 Typless 的日常操作。
- **【新同步】** [webscraping-ai-automation](./composio-skills/webscraping-ai-automation/)：透過 Composio／Rube MCP 自動化 Webscraping AI 的日常操作。
- **【新同步】** [winston-ai-automation](./composio-skills/winston-ai-automation/)：透過 Composio／Rube MCP 自動化 Winston AI 的日常操作。
- **【新同步】** [wit-ai-automation](./composio-skills/wit-ai-automation/)：透過 Composio／Rube MCP 自動化 Wit AI 的日常操作。
- **【新同步】** [wolfram-alpha-api-automation](./composio-skills/wolfram-alpha-api-automation/)：透過 Composio／Rube MCP 自動化 Wolfram Alpha API 的日常操作。
- **【新同步】** [writer-automation](./composio-skills/writer-automation/)：透過 Composio／Rube MCP 自動化 Writer 的日常操作。
- **【新同步】** [yousearch-automation](./composio-skills/yousearch-automation/)：透過 Composio／Rube MCP 自動化 Yousearch 的日常操作。
- **【新同步】** [zenrows-automation](./composio-skills/zenrows-automation/)：透過 Composio／Rube MCP 自動化 Zenrows 的日常操作。
- **【新同步】** [zenserp-automation](./composio-skills/zenserp-automation/)：透過 Composio／Rube MCP 自動化 Zenserp 的日常操作。
- **【新同步】** [zyte-api-automation](./composio-skills/zyte-api-automation/)：透過 Composio／Rube MCP 自動化 Zyte API 的日常操作。

#### 行銷、內容與社群

- **【新同步】** [abyssale-automation](./composio-skills/abyssale-automation/)：透過 Composio／Rube MCP 自動化 Abyssale 的日常操作。
- **【新同步】** [active-campaign-automation](./composio-skills/active-campaign-automation/)：透過 Composio／Rube MCP 自動化 ActiveCampaign 的日常操作。
- **【新同步】** [ahrefs-automation](./composio-skills/ahrefs-automation/)：用 Ahrefs 做 SEO 研究：分析反向連結、關鍵字、網域指標與自然排名。
- **【新同步】** [amcards-automation](./composio-skills/amcards-automation/)：透過 Composio／Rube MCP 自動化 Amcards 的日常操作。
- **【新同步】** [ayrshare-automation](./composio-skills/ayrshare-automation/)：透過 Composio／Rube MCP 自動化 Ayrshare 的日常操作。
- **【新同步】** [bannerbear-automation](./composio-skills/bannerbear-automation/)：透過 Composio／Rube MCP 自動化 Bannerbear 的日常操作。
- **【新同步】** [brandfetch-automation](./composio-skills/brandfetch-automation/)：透過 Composio／Rube MCP 自動化 Brandfetch 的日常操作。
- **【新同步】** [campaign-cleaner-automation](./composio-skills/campaign-cleaner-automation/)：透過 Composio／Rube MCP 自動化 Campaign Cleaner 的日常操作。
- **【新同步】** [campayn-automation](./composio-skills/campayn-automation/)：透過 Composio／Rube MCP 自動化 Campayn 的日常操作。
- **【新同步】** [canvas-automation](./composio-skills/canvas-automation/)：透過 Composio／Rube MCP 自動化 Canvas 的日常操作。
- **【新同步】** [cardly-automation](./composio-skills/cardly-automation/)：透過 Composio／Rube MCP 自動化 Cardly 的日常操作。
- **【新同步】** [contentful-automation](./composio-skills/contentful-automation/)：操作 Contentful 無頭 CMS：列出空間、讀取中繼資料並更新設定。
- **【新同步】** [contentful-graphql-automation](./composio-skills/contentful-graphql-automation/)：透過 Composio／Rube MCP 自動化 Contentful Graphql 的日常操作。
- **【新同步】** [deadline-funnel-automation](./composio-skills/deadline-funnel-automation/)：透過 Composio／Rube MCP 自動化 Deadline Funnel 的日常操作。
- **【新同步】** [doppler-marketing-automation-automation](./composio-skills/doppler-marketing-automation-automation/)：透過 Composio／Rube MCP 自動化 Doppler Marketing Automation 的日常操作。
- **【新同步】** [endorsal-automation](./composio-skills/endorsal-automation/)：透過 Composio／Rube MCP 自動化 Endorsal 的日常操作。
- **【新同步】** [facebook-automation](./composio-skills/facebook-automation/)：管理 Facebook 粉專：貼文、排程、影片、Messenger 與互動。
- **【新同步】** [fomo-automation](./composio-skills/fomo-automation/)：透過 Composio／Rube MCP 自動化 Fomo 的日常操作。
- **【新同步】** [gatherup-automation](./composio-skills/gatherup-automation/)：透過 Composio／Rube MCP 自動化 Gatherup 的日常操作。
- **【新同步】** [goodbits-automation](./composio-skills/goodbits-automation/)：透過 Composio／Rube MCP 自動化 Goodbits 的日常操作。
- **【新同步】** [goody-automation](./composio-skills/goody-automation/)：透過 Composio／Rube MCP 自動化 Goody 的日常操作。
- **【新同步】** [hashnode-automation](./composio-skills/hashnode-automation/)：透過 Composio／Rube MCP 自動化 Hashnode 的日常操作。
- **【新同步】** [hyperise-automation](./composio-skills/hyperise-automation/)：透過 Composio／Rube MCP 自動化 Hyperise 的日常操作。
- **【新同步】** [metaads-automation](./composio-skills/metaads-automation/)：透過 Composio／Rube MCP 自動化 Metaads 的日常操作。
- **【新同步】** [mopinion-automation](./composio-skills/mopinion-automation/)：透過 Composio／Rube MCP 自動化 Mopinion 的日常操作。
- **【新同步】** [moz-automation](./composio-skills/moz-automation/)：透過 Composio／Rube MCP 自動化 Moz 的日常操作。
- **【新同步】** [omnisend-automation](./composio-skills/omnisend-automation/)：操作 Omnisend 電商行銷：聯絡人、批次作業與訂閱分眾。
- **【新同步】** [placid-automation](./composio-skills/placid-automation/)：透過 Composio／Rube MCP 自動化 Placid 的日常操作。
- **【新同步】** [platerecognizer-automation](./composio-skills/platerecognizer-automation/)：透過 Composio／Rube MCP 自動化 Platerecognizer 的日常操作。
- **【新同步】** [poptin-automation](./composio-skills/poptin-automation/)：透過 Composio／Rube MCP 自動化 Poptin 的日常操作。
- **【新同步】** [prismic-automation](./composio-skills/prismic-automation/)：操作 Prismic 無頭 CMS：查詢文件、搜尋內容與管理版本。
- **【新同步】** [ravenseotools-automation](./composio-skills/ravenseotools-automation/)：透過 Composio／Rube MCP 自動化 Ravenseotools 的日常操作。
- **【新同步】** [refiner-automation](./composio-skills/refiner-automation/)：透過 Composio／Rube MCP 自動化 Refiner 的日常操作。
- **【新同步】** [remarkety-automation](./composio-skills/remarkety-automation/)：透過 Composio／Rube MCP 自動化 Remarkety 的日常操作。
- **【新同步】** [retently-automation](./composio-skills/retently-automation/)：透過 Composio／Rube MCP 自動化 Retently 的日常操作。
- **【新同步】** [ritekit-automation](./composio-skills/ritekit-automation/)：透過 Composio／Rube MCP 自動化 Ritekit 的日常操作。
- **【新同步】** [rosette-text-analytics-automation](./composio-skills/rosette-text-analytics-automation/)：透過 Composio／Rube MCP 自動化 Rosette Text Analytics 的日常操作。
- **【新同步】** [satismeter-automation](./composio-skills/satismeter-automation/)：透過 Composio／Rube MCP 自動化 Satismeter 的日常操作。
- **【新同步】** [seismic-automation](./composio-skills/seismic-automation/)：透過 Composio／Rube MCP 自動化 Seismic 的日常操作。
- **【新同步】** [semrush-automation](./composio-skills/semrush-automation/)：用 SEMrush 研究關鍵字、自然排名、反向連結與競爭難度。
- **【新同步】** [simple-analytics-automation](./composio-skills/simple-analytics-automation/)：透過 Composio／Rube MCP 自動化 Simple Analytics 的日常操作。
- **【新同步】** [simplesat-automation](./composio-skills/simplesat-automation/)：透過 Composio／Rube MCP 自動化 Simplesat 的日常操作。
- **【新同步】** [spotify-automation](./composio-skills/spotify-automation/)：管理 Spotify 播放清單、搜尋音樂、控制播放與讀取個人資料。
- **【新同步】** [stannp-automation](./composio-skills/stannp-automation/)：透過 Composio／Rube MCP 自動化 Stannp 的日常操作。
- **【新同步】** [tapfiliate-automation](./composio-skills/tapfiliate-automation/)：透過 Composio／Rube MCP 自動化 Tapfiliate 的日常操作。
- **【新同步】** [thanks-io-automation](./composio-skills/thanks-io-automation/)：透過 Composio／Rube MCP 自動化 Thanks IO 的日常操作。
- **【新同步】** [toneden-automation](./composio-skills/toneden-automation/)：透過 Composio／Rube MCP 自動化 Toneden 的日常操作。
- **【新同步】** [twitch-automation](./composio-skills/twitch-automation/)：透過 Composio／Rube MCP 自動化 Twitch 的日常操作。
- **【新同步】** [typefully-automation](./composio-skills/typefully-automation/)：透過 Composio／Rube MCP 自動化 Typefully 的日常操作。
- **【新同步】** [visme-automation](./composio-skills/visme-automation/)：透過 Composio／Rube MCP 自動化 Visme 的日常操作。

#### 財務、會計與金流

- **【新同步】** [alchemy-automation](./composio-skills/alchemy-automation/)：透過 Composio／Rube MCP 自動化 Alchemy 的日常操作。
- **【新同步】** [altoviz-automation](./composio-skills/altoviz-automation/)：透過 Composio／Rube MCP 自動化 Altoviz 的日常操作。
- **【新同步】** [beaconchain-automation](./composio-skills/beaconchain-automation/)：透過 Composio／Rube MCP 自動化 Beaconchain 的日常操作。
- **【新同步】** [bench-automation](./composio-skills/bench-automation/)：透過 Composio／Rube MCP 自動化 Bench 的日常操作。
- **【新同步】** [blocknative-automation](./composio-skills/blocknative-automation/)：透過 Composio／Rube MCP 自動化 Blocknative 的日常操作。
- **【新同步】** [braintree-automation](./composio-skills/braintree-automation/)：管理 Braintree 金流：客戶、訂閱、付款方式與交易。
- **【新同步】** [brex-automation](./composio-skills/brex-automation/)：透過 Composio／Rube MCP 自動化 Brex 的日常操作。
- **【新同步】** [brex-staging-automation](./composio-skills/brex-staging-automation/)：透過 Composio／Rube MCP 自動化 Brex Staging 的日常操作。
- **【新同步】** [btcpay-server-automation](./composio-skills/btcpay-server-automation/)：透過 Composio／Rube MCP 自動化 Btcpay Server 的日常操作。
- **【新同步】** [coinbase-automation](./composio-skills/coinbase-automation/)：列出並管理 Coinbase 加密貨幣錢包、帳戶與投資組合資料。
- **【新同步】** [coupa-automation](./composio-skills/coupa-automation/)：透過 Composio／Rube MCP 自動化 Coupa 的日常操作。
- **【新同步】** [elorus-automation](./composio-skills/elorus-automation/)：透過 Composio／Rube MCP 自動化 Elorus 的日常操作。
- **【新同步】** [fidel-api-automation](./composio-skills/fidel-api-automation/)：透過 Composio／Rube MCP 自動化 Fidel API 的日常操作。
- **【新同步】** [finmei-automation](./composio-skills/finmei-automation/)：透過 Composio／Rube MCP 自動化 Finmei 的日常操作。
- **【新同步】** [fixer-automation](./composio-skills/fixer-automation/)：透過 Composio／Rube MCP 自動化 Fixer 的日常操作。
- **【新同步】** [fixer-io-automation](./composio-skills/fixer-io-automation/)：透過 Composio／Rube MCP 自動化 Fixer IO 的日常操作。
- **【新同步】** [flutterwave-automation](./composio-skills/flutterwave-automation/)：透過 Composio／Rube MCP 自動化 Flutterwave 的日常操作。
- **【新同步】** [foursquare-automation](./composio-skills/foursquare-automation/)：透過 Composio／Rube MCP 自動化 Foursquare 的日常操作。
- **【新同步】** [freshbooks-automation](./composio-skills/freshbooks-automation/)：管理 FreshBooks 的公司、專案、工時與請款。
- **【新同步】** [gosquared-automation](./composio-skills/gosquared-automation/)：透過 Composio／Rube MCP 自動化 Gosquared 的日常操作。
- **【新同步】** [gumroad-automation](./composio-skills/gumroad-automation/)：管理 Gumroad 商品、銷售、授權驗證與 webhook。
- **【新同步】** [helcim-automation](./composio-skills/helcim-automation/)：透過 Composio／Rube MCP 自動化 Helcim 的日常操作。
- **【新同步】** [kaleido-automation](./composio-skills/kaleido-automation/)：透過 Composio／Rube MCP 自動化 Kaleido 的日常操作。
- **【新同步】** [kraken-io-automation](./composio-skills/kraken-io-automation/)：透過 Composio／Rube MCP 自動化 Kraken IO 的日常操作。
- **【新同步】** [lemon-squeezy-automation](./composio-skills/lemon-squeezy-automation/)：管理 Lemon Squeezy 商店：商品、訂單、訂閱、顧客與折扣。
- **【新同步】** [lemon_squeezy-automation](./composio-skills/lemon_squeezy-automation/)：透過 Composio／Rube MCP 自動化 Lemon Squeezy 的日常操作。
- **【新同步】** [lexoffice-automation](./composio-skills/lexoffice-automation/)：透過 Composio／Rube MCP 自動化 Lexoffice 的日常操作。
- **【新同步】** [minerstat-automation](./composio-skills/minerstat-automation/)：透過 Composio／Rube MCP 自動化 Minerstat 的日常操作。
- **【新同步】** [moneybird-automation](./composio-skills/moneybird-automation/)：透過 Composio／Rube MCP 自動化 Moneybird 的日常操作。
- **【新同步】** [moonclerk-automation](./composio-skills/moonclerk-automation/)：透過 Composio／Rube MCP 自動化 Moonclerk 的日常操作。
- **【新同步】** [mx-technologies-automation](./composio-skills/mx-technologies-automation/)：透過 Composio／Rube MCP 自動化 MX Technologies 的日常操作。
- **【新同步】** [netsuite-automation](./composio-skills/netsuite-automation/)：操作 Oracle NetSuite ERP：客戶、訂單、發票、庫存與 SuiteQL。
- **【新同步】** [open-sea-automation](./composio-skills/open-sea-automation/)：透過 Composio／Rube MCP 自動化 Open Sea 的日常操作。
- **【新同步】** [plisio-automation](./composio-skills/plisio-automation/)：透過 Composio／Rube MCP 自動化 Plisio 的日常操作。
- **【新同步】** [precoro-automation](./composio-skills/precoro-automation/)：透過 Composio／Rube MCP 自動化 Precoro 的日常操作。
- **【新同步】** [quaderno-automation](./composio-skills/quaderno-automation/)：透過 Composio／Rube MCP 自動化 Quaderno 的日常操作。
- **【新同步】** [quickbooks-automation](./composio-skills/quickbooks-automation/)：用 QuickBooks Online 管理發票、客戶、帳戶與付款。
- **【新同步】** [ramp-automation](./composio-skills/ramp-automation/)：管理 Ramp 企業卡交易、報銷、使用者與費用追蹤。
- **【新同步】** [sage-automation](./composio-skills/sage-automation/)：透過 Composio／Rube MCP 自動化 Sage 的日常操作。
- **【新同步】** [sevdesk-automation](./composio-skills/sevdesk-automation/)：透過 Composio／Rube MCP 自動化 Sevdesk 的日常操作。
- **【新同步】** [splitwise-automation](./composio-skills/splitwise-automation/)：透過 Composio／Rube MCP 自動化 Splitwise 的日常操作。
- **【新同步】** [starton-automation](./composio-skills/starton-automation/)：透過 Composio／Rube MCP 自動化 Starton 的日常操作。
- **【新同步】** [taxjar-automation](./composio-skills/taxjar-automation/)：透過 Composio／Rube MCP 自動化 Taxjar 的日常操作。
- **【新同步】** [venly-automation](./composio-skills/venly-automation/)：透過 Composio／Rube MCP 自動化 Venly 的日常操作。
- **【新同步】** [wave-accounting-automation](./composio-skills/wave-accounting-automation/)：Wave Accounting 預留技能；目前平台尚未提供可用的原生整合工具。
- **【新同步】** [wave_accounting-automation](./composio-skills/wave_accounting-automation/)：透過 Composio／Rube MCP 自動化 Wave Accounting 的日常操作。
- **【新同步】** [xero-automation](./composio-skills/xero-automation/)：用 Xero 管理發票、聯絡人、付款、銀行交易與會計科目。
- **【新同步】** [ynab-automation](./composio-skills/ynab-automation/)：透過 Composio／Rube MCP 自動化 Ynab 的日常操作。
- **【新同步】** [zoho-books-automation](./composio-skills/zoho-books-automation/)：自動化 Zoho Books：開立發票、管理帳單、聯絡人與付款追蹤。
- **【新同步】** [zoho-invoice-automation](./composio-skills/zoho-invoice-automation/)：透過 Composio／Rube MCP 自動化 Zoho Invoice 的日常操作。
- **【新同步】** [zoho_books-automation](./composio-skills/zoho_books-automation/)：透過 Composio／Rube MCP 自動化 Zoho Books 的日常操作。
- **【新同步】** [zoho_invoice-automation](./composio-skills/zoho_invoice-automation/)：透過 Composio／Rube MCP 自動化 Zoho Invoice 的日常操作。

#### 電商、零售與物流

- **【新同步】** [amazon-automation](./composio-skills/amazon-automation/)：透過 Composio／Rube MCP 自動化 Amazon 的日常操作。
- **【新同步】** [asin-data-api-automation](./composio-skills/asin-data-api-automation/)：透過 Composio／Rube MCP 自動化 Asin Data API 的日常操作。
- **【新同步】** [baselinker-automation](./composio-skills/baselinker-automation/)：透過 Composio／Rube MCP 自動化 Baselinker 的日常操作。
- **【新同步】** [bestbuy-automation](./composio-skills/bestbuy-automation/)：透過 Composio／Rube MCP 自動化 Bestbuy 的日常操作。
- **【新同步】** [booqable-automation](./composio-skills/booqable-automation/)：透過 Composio／Rube MCP 自動化 Booqable 的日常操作。
- **【新同步】** [brightpearl-automation](./composio-skills/brightpearl-automation/)：透過 Composio／Rube MCP 自動化 Brightpearl 的日常操作。
- **【新同步】** [cloudcart-automation](./composio-skills/cloudcart-automation/)：透過 Composio／Rube MCP 自動化 Cloudcart 的日常操作。
- **【新同步】** [cults-automation](./composio-skills/cults-automation/)：透過 Composio／Rube MCP 自動化 Cults 的日常操作。
- **【新同步】** [detrack-automation](./composio-skills/detrack-automation/)：透過 Composio／Rube MCP 自動化 Detrack 的日常操作。
- **【新同步】** [dpd2-automation](./composio-skills/dpd2-automation/)：透過 Composio／Rube MCP 自動化 Dpd2 的日常操作。
- **【新同步】** [finerworks-automation](./composio-skills/finerworks-automation/)：透過 Composio／Rube MCP 自動化 Finerworks 的日常操作。
- **【新同步】** [instacart-automation](./composio-skills/instacart-automation/)：透過 Composio／Rube MCP 自動化 Instacart 的日常操作。
- **【新同步】** [junglescout-automation](./composio-skills/junglescout-automation/)：透過 Composio／Rube MCP 自動化 Junglescout 的日常操作。
- **【新同步】** [loyverse-automation](./composio-skills/loyverse-automation/)：透過 Composio／Rube MCP 自動化 Loyverse 的日常操作。
- **【新同步】** [optimoroute-automation](./composio-skills/optimoroute-automation/)：透過 Composio／Rube MCP 自動化 Optimoroute 的日常操作。
- **【新同步】** [payhip-automation](./composio-skills/payhip-automation/)：透過 Composio／Rube MCP 自動化 Payhip 的日常操作。
- **【新同步】** [printautopilot-automation](./composio-skills/printautopilot-automation/)：透過 Composio／Rube MCP 自動化 Printautopilot 的日常操作。
- **【新同步】** [retailed-automation](./composio-skills/retailed-automation/)：透過 Composio／Rube MCP 自動化 Retailed 的日常操作。
- **【新同步】** [route4me-automation](./composio-skills/route4me-automation/)：透過 Composio／Rube MCP 自動化 Route4me 的日常操作。
- **【新同步】** [shipengine-automation](./composio-skills/shipengine-automation/)：透過 Composio／Rube MCP 自動化 Shipengine 的日常操作。
- **【新同步】** [sidetracker-automation](./composio-skills/sidetracker-automation/)：透過 Composio／Rube MCP 自動化 Sidetracker 的日常操作。
- **【新同步】** [storeganise-automation](./composio-skills/storeganise-automation/)：透過 Composio／Rube MCP 自動化 Storeganise 的日常操作。
- **【新同步】** [storerocket-automation](./composio-skills/storerocket-automation/)：透過 Composio／Rube MCP 自動化 Storerocket 的日常操作。
- **【新同步】** [zoho-inventory-automation](./composio-skills/zoho-inventory-automation/)：透過 Composio／Rube MCP 自動化 Zoho Inventory 的日常操作。
- **【新同步】** [zoho_inventory-automation](./composio-skills/zoho_inventory-automation/)：透過 Composio／Rube MCP 自動化 Zoho Inventory 的日常操作。
- **【新同步】** [zylvie-automation](./composio-skills/zylvie-automation/)：透過 Composio／Rube MCP 自動化 Zylvie 的日常操作。

#### 人資、招募與生產力

- **【新同步】** [algodocs-automation](./composio-skills/algodocs-automation/)：透過 Composio／Rube MCP 自動化 Algodocs 的日常操作。
- **【新同步】** [appointo-automation](./composio-skills/appointo-automation/)：透過 Composio／Rube MCP 自動化 Appointo 的日常操作。
- **【新同步】** [ashby-automation](./composio-skills/ashby-automation/)：自動化 Ashby 招募流程：候選人、職缺、申請、面試與筆記。
- **【新同步】** [async-interview-automation](./composio-skills/async-interview-automation/)：透過 Composio／Rube MCP 自動化 Async Interview 的日常操作。
- **【新同步】** [beeminder-automation](./composio-skills/beeminder-automation/)：透過 Composio／Rube MCP 自動化 Beeminder 的日常操作。
- **【新同步】** [boloforms-automation](./composio-skills/boloforms-automation/)：透過 Composio／Rube MCP 自動化 Boloforms 的日常操作。
- **【新同步】** [boxhero-automation](./composio-skills/boxhero-automation/)：透過 Composio／Rube MCP 自動化 Boxhero 的日常操作。
- **【新同步】** [breezy-hr-automation](./composio-skills/breezy-hr-automation/)：透過 Composio／Rube MCP 自動化 Breezy HR 的日常操作。
- **【新同步】** [byteforms-automation](./composio-skills/byteforms-automation/)：透過 Composio／Rube MCP 自動化 Byteforms 的日常操作。
- **【新同步】** [cal-automation](./composio-skills/cal-automation/)：透過 Composio／Rube MCP 自動化 Cal 的日常操作。
- **【新同步】** [calendarhero-automation](./composio-skills/calendarhero-automation/)：透過 Composio／Rube MCP 自動化 Calendarhero 的日常操作。
- **【新同步】** [cats-automation](./composio-skills/cats-automation/)：透過 Composio／Rube MCP 自動化 Cats 的日常操作。
- **【新同步】** [cdr-platform-automation](./composio-skills/cdr-platform-automation/)：透過 Composio／Rube MCP 自動化 Cdr Platform 的日常操作。
- **【新同步】** [chmeetings-automation](./composio-skills/chmeetings-automation/)：透過 Composio／Rube MCP 自動化 Chmeetings 的日常操作。
- **【新同步】** [clickmeeting-automation](./composio-skills/clickmeeting-automation/)：透過 Composio／Rube MCP 自動化 Clickmeeting 的日常操作。
- **【新同步】** [clockify-automation](./composio-skills/clockify-automation/)：用 Clockify 建立與管理工時紀錄、工作區與使用者。
- **【新同步】** [deel-automation](./composio-skills/deel-automation/)：透過 Composio／Rube MCP 自動化 Deel 的日常操作。
- **【新同步】** [desktime-automation](./composio-skills/desktime-automation/)：透過 Composio／Rube MCP 自動化 Desktime 的日常操作。
- **【新同步】** [docsumo-automation](./composio-skills/docsumo-automation/)：透過 Composio／Rube MCP 自動化 Docsumo 的日常操作。
- **【新同步】** [dropbox-sign-automation](./composio-skills/dropbox-sign-automation/)：透過 Composio／Rube MCP 自動化 Dropbox Sign 的日常操作。
- **【新同步】** [etermin-automation](./composio-skills/etermin-automation/)：透過 Composio／Rube MCP 自動化 Etermin 的日常操作。
- **【新同步】** [eventbrite-automation](./composio-skills/eventbrite-automation/)：管理 Eventbrite 活動、參加者、主辦單位與分類。
- **【新同步】** [everhour-automation](./composio-skills/everhour-automation/)：透過 Composio／Rube MCP 自動化 Everhour 的日常操作。
- **【新同步】** [excel-automation](./composio-skills/excel-automation/)：建立活頁簿、讀寫儲存格並格式化 Excel／Google Sheets 試算表。
- **【新同步】** [exist-automation](./composio-skills/exist-automation/)：透過 Composio／Rube MCP 自動化 Exist 的日常操作。
- **【新同步】** [factorial-automation](./composio-skills/factorial-automation/)：透過 Composio／Rube MCP 自動化 Factorial 的日常操作。
- **【新同步】** [fillout-forms-automation](./composio-skills/fillout-forms-automation/)：透過 Composio／Rube MCP 自動化 Fillout 的日常操作。
- **【新同步】** [fillout_forms-automation](./composio-skills/fillout_forms-automation/)：透過 Composio／Rube MCP 自動化 Fillout 的日常操作。
- **【新同步】** [formbricks-automation](./composio-skills/formbricks-automation/)：透過 Composio／Rube MCP 自動化 Formbricks 的日常操作。
- **【新同步】** [formcarry-automation](./composio-skills/formcarry-automation/)：透過 Composio／Rube MCP 自動化 Formcarry 的日常操作。
- **【新同步】** [formdesk-automation](./composio-skills/formdesk-automation/)：透過 Composio／Rube MCP 自動化 Formdesk 的日常操作。
- **【新同步】** [formsite-automation](./composio-skills/formsite-automation/)：透過 Composio／Rube MCP 自動化 Formsite 的日常操作。
- **【新同步】** [getform-automation](./composio-skills/getform-automation/)：透過 Composio／Rube MCP 自動化 Getform 的日常操作。
- **【新同步】** [gigasheet-automation](./composio-skills/gigasheet-automation/)：透過 Composio／Rube MCP 自動化 Gigasheet 的日常操作。
- **【新同步】** [google-address-validation-automation](./composio-skills/google-address-validation-automation/)：透過 Composio／Rube MCP 自動化 Google Address Validation 的日常操作。
- **【新同步】** [google-admin-automation](./composio-skills/google-admin-automation/)：透過 Composio／Rube MCP 自動化 Google Workspace Admin 的日常操作。
- **【新同步】** [google-classroom-automation](./composio-skills/google-classroom-automation/)：透過 Composio／Rube MCP 自動化 Google Classroom 的日常操作。
- **【新同步】** [google-cloud-vision-automation](./composio-skills/google-cloud-vision-automation/)：透過 Composio／Rube MCP 自動化 Google Cloud Vision 的日常操作。
- **【新同步】** [google-maps-automation](./composio-skills/google-maps-automation/)：透過 Composio／Rube MCP 自動化 Google Maps 的日常操作。
- **【新同步】** [google-search-console-automation](./composio-skills/google-search-console-automation/)：透過 Composio／Rube MCP 自動化 Google Search Console 的日常操作。
- **【新同步】** [google_admin-automation](./composio-skills/google_admin-automation/)：透過 Composio／Rube MCP 自動化 Google Admin 的日常操作。
- **【新同步】** [google_classroom-automation](./composio-skills/google_classroom-automation/)：透過 Composio／Rube MCP 自動化 Google Classroom 的日常操作。
- **【新同步】** [google_maps-automation](./composio-skills/google_maps-automation/)：透過 Composio／Rube MCP 自動化 Google Maps 的日常操作。
- **【新同步】** [google_search_console-automation](./composio-skills/google_search_console-automation/)：透過 Composio／Rube MCP 自動化 Google Search Console 的日常操作。
- **【新同步】** [googlecalendar-automation](./composio-skills/googlecalendar-automation/)：透過 Composio／Rube MCP 自動化 Google Calendar 的日常操作。
- **【新同步】** [googledocs-automation](./composio-skills/googledocs-automation/)：透過 Composio／Rube MCP 自動化 Google Docs 的日常操作。
- **【新同步】** [googledrive-automation](./composio-skills/googledrive-automation/)：透過 Composio／Rube MCP 自動化 Google Drive 的日常操作。
- **【新同步】** [googlemeet-automation](./composio-skills/googlemeet-automation/)：透過 Composio／Rube MCP 自動化 Google Meet 的日常操作。
- **【新同步】** [googlephotos-automation](./composio-skills/googlephotos-automation/)：透過 Composio／Rube MCP 自動化 Google Photos 的日常操作。
- **【新同步】** [googleslides-automation](./composio-skills/googleslides-automation/)：透過 Composio／Rube MCP 自動化 Google Slides 的日常操作。
- **【新同步】** [googlesuper-automation](./composio-skills/googlesuper-automation/)：透過 Composio／Rube MCP 自動化 Google Super 的日常操作。
- **【新同步】** [googletasks-automation](./composio-skills/googletasks-automation/)：透過 Composio／Rube MCP 自動化 googletasks 的日常操作。
- **【新同步】** [habitica-automation](./composio-skills/habitica-automation/)：透過 Composio／Rube MCP 自動化 Habitica 的日常操作。
- **【新同步】** [harvest-automation](./composio-skills/harvest-automation/)：用 Harvest 記錄工時，並管理專案、客戶、任務與請款。
- **【新同步】** [icims-talent-cloud-automation](./composio-skills/icims-talent-cloud-automation/)：透過 Composio／Rube MCP 自動化 Icims Talent Cloud 的日常操作。
- **【新同步】** [jotform-automation](./composio-skills/jotform-automation/)：列出 Jotform 表單、管理使用者、查看活動紀錄與方案。
- **【新同步】** [kickbox-automation](./composio-skills/kickbox-automation/)：透過 Composio／Rube MCP 自動化 Kickbox 的日常操作。
- **【新同步】** [lever-automation](./composio-skills/lever-automation/)：自動化 Lever 招募：機會、職缺、申請流程階段與候選人標籤。
- **【新同步】** [lever-sandbox-automation](./composio-skills/lever-sandbox-automation/)：透過 Composio／Rube MCP 自動化 Lever Sandbox 的日常操作。
- **【新同步】** [leverly-automation](./composio-skills/leverly-automation/)：透過 Composio／Rube MCP 自動化 Leverly 的日常操作。
- **【新同步】** [mapbox-automation](./composio-skills/mapbox-automation/)：透過 Composio／Rube MCP 自動化 Mapbox 的日常操作。
- **【新同步】** [mx-toolbox-automation](./composio-skills/mx-toolbox-automation/)：透過 Composio／Rube MCP 自動化 Mx Toolbox 的日常操作。
- **【新同步】** [oncehub-automation](./composio-skills/oncehub-automation/)：透過 Composio／Rube MCP 自動化 Oncehub 的日常操作。
- **【新同步】** [pandadoc-automation](./composio-skills/pandadoc-automation/)：用 PandaDoc 建立文件、管理聯絡人、範本、資料夾與簽署狀態。
- **【新同步】** [recruitee-automation](./composio-skills/recruitee-automation/)：透過 Composio／Rube MCP 自動化 Recruitee 的日常操作。
- **【新同步】** [rippling-automation](./composio-skills/rippling-automation/)：透過 Composio／Rube MCP 自動化 Rippling 的日常操作。
- **【新同步】** [sap-successfactors-automation](./composio-skills/sap-successfactors-automation/)：透過 Composio／Rube MCP 自動化 SAP SuccessFactors 的日常操作。
- **【新同步】** [share-point-automation](./composio-skills/share-point-automation/)：管理 SharePoint／OneDrive 網站、清單、文件、資料夾與搜尋。
- **【新同步】** [share_point-automation](./composio-skills/share_point-automation/)：透過 Composio／Rube MCP 自動化 SharePoint 的日常操作。
- **【新同步】** [smartrecruiters-automation](./composio-skills/smartrecruiters-automation/)：透過 Composio／Rube MCP 自動化 Smartrecruiters 的日常操作。
- **【新同步】** [survey-monkey-automation](./composio-skills/survey-monkey-automation/)：建立 SurveyMonkey 問卷、收集回覆並管理收集器。
- **【新同步】** [survey_monkey-automation](./composio-skills/survey_monkey-automation/)：透過 Composio／Rube MCP 自動化 SurveyMonkey 的日常操作。
- **【新同步】** [talenthr-automation](./composio-skills/talenthr-automation/)：透過 Composio／Rube MCP 自動化 Talenthr 的日常操作。
- **【新同步】** [tally-automation](./composio-skills/tally-automation/)：透過 Composio／Rube MCP 自動化 Tally 的日常操作。
- **【新同步】** [tapform-automation](./composio-skills/tapform-automation/)：透過 Composio／Rube MCP 自動化 Tapform 的日常操作。
- **【新同步】** [ticktick-automation](./composio-skills/ticktick-automation/)：透過 Composio／Rube MCP 自動化 Ticktick 的日常操作。
- **【新同步】** [timecamp-automation](./composio-skills/timecamp-automation/)：透過 Composio／Rube MCP 自動化 Timecamp 的日常操作。
- **【新同步】** [timekit-automation](./composio-skills/timekit-automation/)：透過 Composio／Rube MCP 自動化 Timekit 的日常操作。
- **【新同步】** [timelink-automation](./composio-skills/timelink-automation/)：透過 Composio／Rube MCP 自動化 Timelink 的日常操作。
- **【新同步】** [timely-automation](./composio-skills/timely-automation/)：透過 Composio／Rube MCP 自動化 Timely 的日常操作。
- **【新同步】** [toggl-automation](./composio-skills/toggl-automation/)：用 Toggl Track 記錄工時，並管理專案、客戶、標籤與工作區。
- **【新同步】** [workable-automation](./composio-skills/workable-automation/)：透過 Composio／Rube MCP 自動化 Workable 的日常操作。
- **【新同步】** [workday-automation](./composio-skills/workday-automation/)：處理 Workday 人資作業：員工資料、請假申請與假勤餘額。

#### 設計、媒體與檔案

- **【新同步】** [abstract-automation](./composio-skills/abstract-automation/)：透過 Composio／Rube MCP 自動化 Abstract 的日常操作。
- **【新同步】** [adobe-automation](./composio-skills/adobe-automation/)：透過 Composio／Rube MCP 自動化 Adobe 的日常操作。
- **【新同步】** [api2pdf-automation](./composio-skills/api2pdf-automation/)：透過 Composio／Rube MCP 自動化 Api2pdf 的日常操作。
- **【新同步】** [apiflash-automation](./composio-skills/apiflash-automation/)：透過 Composio／Rube MCP 自動化 Apiflash 的日常操作。
- **【新同步】** [bidsketch-automation](./composio-skills/bidsketch-automation/)：透過 Composio／Rube MCP 自動化 Bidsketch 的日常操作。
- **【新同步】** [carbone-automation](./composio-skills/carbone-automation/)：透過 Composio／Rube MCP 自動化 Carbone 的日常操作。
- **【新同步】** [cloudconvert-automation](./composio-skills/cloudconvert-automation/)：透過 Composio／Rube MCP 自動化 Cloudconvert 的日常操作。
- **【新同步】** [cloudlayer-automation](./composio-skills/cloudlayer-automation/)：透過 Composio／Rube MCP 自動化 Cloudlayer 的日常操作。
- **【新同步】** [convertapi-automation](./composio-skills/convertapi-automation/)：透過 Composio／Rube MCP 自動化 Convertapi 的日常操作。
- **【新同步】** [craftmypdf-automation](./composio-skills/craftmypdf-automation/)：透過 Composio／Rube MCP 自動化 Craftmypdf 的日常操作。
- **【新同步】** [draftable-automation](./composio-skills/draftable-automation/)：透過 Composio／Rube MCP 自動化 Draftable 的日常操作。
- **【新同步】** [dreamstudio-automation](./composio-skills/dreamstudio-automation/)：透過 Composio／Rube MCP 自動化 Dreamstudio 的日常操作。
- **【新同步】** [encodian-automation](./composio-skills/encodian-automation/)：透過 Composio／Rube MCP 自動化 Encodian 的日常操作。
- **【新同步】** [files-com-automation](./composio-skills/files-com-automation/)：透過 Composio／Rube MCP 自動化 Files Com 的日常操作。
- **【新同步】** [gamma-automation](./composio-skills/gamma-automation/)：透過 Composio／Rube MCP 自動化 Gamma 的日常操作。
- **【新同步】** [gift-up-automation](./composio-skills/gift-up-automation/)：透過 Composio／Rube MCP 自動化 Gift Up 的日常操作。
- **【新同步】** [giphy-automation](./composio-skills/giphy-automation/)：透過 Composio／Rube MCP 自動化 Giphy 的日常操作。
- **【新同步】** [heygen-automation](./composio-skills/heygen-automation/)：用 HeyGen 產生 AI 影片、瀏覽虛擬人、套用範本並追蹤狀態。
- **【新同步】** [heyzine-automation](./composio-skills/heyzine-automation/)：透過 Composio／Rube MCP 自動化 Heyzine 的日常操作。
- **【新同步】** [html-to-image-automation](./composio-skills/html-to-image-automation/)：透過 Composio／Rube MCP 自動化 Html To Image 的日常操作。
- **【新同步】** [imgbb-automation](./composio-skills/imgbb-automation/)：透過 Composio／Rube MCP 自動化 Imgbb 的日常操作。
- **【新同步】** [lodgify-automation](./composio-skills/lodgify-automation/)：透過 Composio／Rube MCP 自動化 Lodgify 的日常操作。
- **【新同步】** [logo-dev-automation](./composio-skills/logo-dev-automation/)：透過 Composio／Rube MCP 自動化 Logo Dev 的日常操作。
- **【新同步】** [loomio-automation](./composio-skills/loomio-automation/)：透過 Composio／Rube MCP 自動化 Loomio 的日常操作。
- **【新同步】** [modelry-automation](./composio-skills/modelry-automation/)：透過 Composio／Rube MCP 自動化 Modelry 的日常操作。
- **【新同步】** [mural-automation](./composio-skills/mural-automation/)：透過 Composio／Rube MCP 自動化 Mural 的日常操作。
- **【新同步】** [pdf-api-io-automation](./composio-skills/pdf-api-io-automation/)：透過 Composio／Rube MCP 自動化 PDF API IO 的日常操作。
- **【新同步】** [pdf-co-automation](./composio-skills/pdf-co-automation/)：透過 Composio／Rube MCP 自動化 PDF co 的日常操作。
- **【新同步】** [pdf4me-automation](./composio-skills/pdf4me-automation/)：透過 Composio／Rube MCP 自動化 Pdf4me 的日常操作。
- **【新同步】** [pdfless-automation](./composio-skills/pdfless-automation/)：透過 Composio／Rube MCP 自動化 Pdfless 的日常操作。
- **【新同步】** [pdfmonkey-automation](./composio-skills/pdfmonkey-automation/)：透過 Composio／Rube MCP 自動化 Pdfmonkey 的日常操作。
- **【新同步】** [pexels-automation](./composio-skills/pexels-automation/)：透過 Composio／Rube MCP 自動化 Pexels 的日常操作。
- **【新同步】** [remove-bg-automation](./composio-skills/remove-bg-automation/)：透過 Composio／Rube MCP 自動化 Remove Bg 的日常操作。
- **【新同步】** [screenshot-fyi-automation](./composio-skills/screenshot-fyi-automation/)：透過 Composio／Rube MCP 自動化 Screenshot Fyi 的日常操作。
- **【新同步】** [screenshotone-automation](./composio-skills/screenshotone-automation/)：透過 Composio／Rube MCP 自動化 Screenshotone 的日常操作。
- **【新同步】** [shortpixel-automation](./composio-skills/shortpixel-automation/)：透過 Composio／Rube MCP 自動化 Shortpixel 的日常操作。
- **【新同步】** [shotstack-automation](./composio-skills/shotstack-automation/)：透過 Composio／Rube MCP 自動化 Shotstack 的日常操作。
- **【新同步】** [smugmug-automation](./composio-skills/smugmug-automation/)：透過 Composio／Rube MCP 自動化 Smugmug 的日常操作。
- **【新同步】** [spotlightr-automation](./composio-skills/spotlightr-automation/)：透過 Composio／Rube MCP 自動化 Spotlightr 的日常操作。
- **【新同步】** [templated-automation](./composio-skills/templated-automation/)：透過 Composio／Rube MCP 自動化 Templated 的日常操作。
- **【新同步】** [veo-automation](./composio-skills/veo-automation/)：透過 Composio／Rube MCP 自動化 Veo 的日常操作。
- **【新同步】** [zeplin-automation](./composio-skills/zeplin-automation/)：透過 Composio／Rube MCP 自動化 Zeplin 的日常操作。

#### 文件、簽署與表單

- **【新同步】** [better-proposals-automation](./composio-skills/better-proposals-automation/)：透過 Composio／Rube MCP 自動化 Better Proposals 的日常操作。
- **【新同步】** [boldsign-automation](./composio-skills/boldsign-automation/)：透過 Composio／Rube MCP 自動化 Boldsign 的日常操作。
- **【新同步】** [docmosis-automation](./composio-skills/docmosis-automation/)：透過 Composio／Rube MCP 自動化 Docmosis 的日常操作。
- **【新同步】** [docnify-automation](./composio-skills/docnify-automation/)：透過 Composio／Rube MCP 自動化 Docnify 的日常操作。
- **【新同步】** [docugenerate-automation](./composio-skills/docugenerate-automation/)：透過 Composio／Rube MCP 自動化 Docugenerate 的日常操作。
- **【新同步】** [documenso-automation](./composio-skills/documenso-automation/)：透過 Composio／Rube MCP 自動化 Documenso 的日常操作。
- **【新同步】** [documint-automation](./composio-skills/documint-automation/)：透過 Composio／Rube MCP 自動化 Documint 的日常操作。
- **【新同步】** [docupilot-automation](./composio-skills/docupilot-automation/)：透過 Composio／Rube MCP 自動化 Docupilot 的日常操作。
- **【新同步】** [docupost-automation](./composio-skills/docupost-automation/)：透過 Composio／Rube MCP 自動化 Docupost 的日常操作。
- **【新同步】** [docuseal-automation](./composio-skills/docuseal-automation/)：透過 Composio／Rube MCP 自動化 Docuseal 的日常操作。
- **【新同步】** [esignatures-io-automation](./composio-skills/esignatures-io-automation/)：透過 Composio／Rube MCP 自動化 Esignatures IO 的日常操作。
- **【新同步】** [eversign-automation](./composio-skills/eversign-automation/)：透過 Composio／Rube MCP 自動化 Eversign 的日常操作。
- **【新同步】** [feathery-automation](./composio-skills/feathery-automation/)：透過 Composio／Rube MCP 自動化 Feathery 的日常操作。
- **【新同步】** [flexisign-automation](./composio-skills/flexisign-automation/)：透過 Composio／Rube MCP 自動化 Flexisign 的日常操作。
- **【新同步】** [ignisign-automation](./composio-skills/ignisign-automation/)：透過 Composio／Rube MCP 自動化 Ignisign 的日常操作。
- **【新同步】** [signaturely-automation](./composio-skills/signaturely-automation/)：透過 Composio／Rube MCP 自動化 Signaturely 的日常操作。
- **【新同步】** [signpath-automation](./composio-skills/signpath-automation/)：透過 Composio／Rube MCP 自動化 Signpath 的日常操作。
- **【新同步】** [signwell-automation](./composio-skills/signwell-automation/)：透過 Composio／Rube MCP 自動化 Signwell 的日常操作。
- **【新同步】** [waiverfile-automation](./composio-skills/waiverfile-automation/)：透過 Composio／Rube MCP 自動化 Waiverfile 的日常操作。

#### 活動、旅遊與生活服務

- **【新同步】** [accredible-certificates-automation](./composio-skills/accredible-certificates-automation/)：透過 Composio／Rube MCP 自動化 Accredible Certificates 的日常操作。
- **【新同步】** [ambient-weather-automation](./composio-skills/ambient-weather-automation/)：透過 Composio／Rube MCP 自動化 Ambient Weather 的日常操作。
- **【新同步】** [api-sports-automation](./composio-skills/api-sports-automation/)：透過 Composio／Rube MCP 自動化 API Sports 的日常操作。
- **【新同步】** [battlenet-automation](./composio-skills/battlenet-automation/)：透過 Composio／Rube MCP 自動化 Battlenet 的日常操作。
- **【新同步】** [blackboard-automation](./composio-skills/blackboard-automation/)：透過 Composio／Rube MCP 自動化 Blackboard 的日常操作。
- **【新同步】** [bookingmood-automation](./composio-skills/bookingmood-automation/)：透過 Composio／Rube MCP 自動化 Bookingmood 的日常操作。
- **【新同步】** [certifier-automation](./composio-skills/certifier-automation/)：透過 Composio／Rube MCP 自動化 Certifier 的日常操作。
- **【新同步】** [classmarker-automation](./composio-skills/classmarker-automation/)：透過 Composio／Rube MCP 自動化 Classmarker 的日常操作。
- **【新同步】** [college-football-data-automation](./composio-skills/college-football-data-automation/)：透過 Composio／Rube MCP 自動化 College Football Data 的日常操作。
- **【新同步】** [d2lbrightspace-automation](./composio-skills/d2lbrightspace-automation/)：透過 Composio／Rube MCP 自動化 D2lbrightspace 的日常操作。
- **【新同步】** [daffy-automation](./composio-skills/daffy-automation/)：透過 Composio／Rube MCP 自動化 Daffy 的日常操作。
- **【新同步】** [demio-automation](./composio-skills/demio-automation/)：透過 Composio／Rube MCP 自動化 Demio 的日常操作。
- **【新同步】** [dungeon-fighter-online-automation](./composio-skills/dungeon-fighter-online-automation/)：透過 Composio／Rube MCP 自動化 Dungeon Fighter Online 的日常操作。
- **【新同步】** [epic-games-automation](./composio-skills/epic-games-automation/)：透過 Composio／Rube MCP 自動化 Epic Games 的日常操作。
- **【新同步】** [eventee-automation](./composio-skills/eventee-automation/)：透過 Composio／Rube MCP 自動化 Eventee 的日常操作。
- **【新同步】** [eventzilla-automation](./composio-skills/eventzilla-automation/)：透過 Composio／Rube MCP 自動化 Eventzilla 的日常操作。
- **【新同步】** [fitbit-automation](./composio-skills/fitbit-automation/)：透過 Composio／Rube MCP 自動化 Fitbit 的日常操作。
- **【新同步】** [givebutter-automation](./composio-skills/givebutter-automation/)：透過 Composio／Rube MCP 自動化 Givebutter 的日常操作。
- **【新同步】** [go-to-webinar-automation](./composio-skills/go-to-webinar-automation/)：透過 Composio／Rube MCP 自動化 GoToWebinar 的日常操作。
- **【新同步】** [humanitix-automation](./composio-skills/humanitix-automation/)：透過 Composio／Rube MCP 自動化 Humanitix 的日常操作。
- **【新同步】** [ko-fi-automation](./composio-skills/ko-fi-automation/)：透過 Composio／Rube MCP 自動化 Ko Fi 的日常操作。
- **【新同步】** [lessonspace-automation](./composio-skills/lessonspace-automation/)：透過 Composio／Rube MCP 自動化 Lessonspace 的日常操作。
- **【新同步】** [linguapop-automation](./composio-skills/linguapop-automation/)：透過 Composio／Rube MCP 自動化 Linguapop 的日常操作。
- **【新同步】** [more-trees-automation](./composio-skills/more-trees-automation/)：透過 Composio／Rube MCP 自動化 More Trees 的日常操作。
- **【新同步】** [nasa-automation](./composio-skills/nasa-automation/)：透過 Composio／Rube MCP 自動化 Nasa 的日常操作。
- **【新同步】** [openweather-api-automation](./composio-skills/openweather-api-automation/)：透過 Composio／Rube MCP 自動化 Openweather API 的日常操作。
- **【新同步】** [raisely-automation](./composio-skills/raisely-automation/)：透過 Composio／Rube MCP 自動化 Raisely 的日常操作。
- **【新同步】** [seat-geek-automation](./composio-skills/seat-geek-automation/)：透過 Composio／Rube MCP 自動化 Seat Geek 的日常操作。
- **【新同步】** [strava-automation](./composio-skills/strava-automation/)：透過 Composio／Rube MCP 自動化 Strava 的日常操作。
- **【新同步】** [sympla-automation](./composio-skills/sympla-automation/)：透過 Composio／Rube MCP 自動化 Sympla 的日常操作。
- **【新同步】** [the-odds-api-automation](./composio-skills/the-odds-api-automation/)：透過 Composio／Rube MCP 自動化 The Odds API 的日常操作。
- **【新同步】** [ticketmaster-automation](./composio-skills/ticketmaster-automation/)：透過 Composio／Rube MCP 自動化 Ticketmaster 的日常操作。
- **【新同步】** [tripadvisor-content-api-automation](./composio-skills/tripadvisor-content-api-automation/)：透過 Composio／Rube MCP 自動化 TripAdvisor 的日常操作。
- **【新同步】** [weathermap-automation](./composio-skills/weathermap-automation/)：透過 Composio／Rube MCP 自動化 Weathermap 的日常操作。
- **【新同步】** [yelp-automation](./composio-skills/yelp-automation/)：透過 Composio／Rube MCP 自動化 Yelp 的日常操作。

#### 地圖、天氣與公共資料

- **【新同步】** [ambee-automation](./composio-skills/ambee-automation/)：透過 Composio／Rube MCP 自動化 Ambee 的日常操作。
- **【新同步】** [census-bureau-automation](./composio-skills/census-bureau-automation/)：透過 Composio／Rube MCP 自動化 Census Bureau 的日常操作。
- **【新同步】** [geocodio-automation](./composio-skills/geocodio-automation/)：透過 Composio／Rube MCP 自動化 Geocodio 的日常操作。
- **【新同步】** [geokeo-automation](./composio-skills/geokeo-automation/)：透過 Composio／Rube MCP 自動化 Geokeo 的日常操作。
- **【新同步】** [graphhopper-automation](./composio-skills/graphhopper-automation/)：透過 Composio／Rube MCP 自動化 Graphhopper 的日常操作。
- **【新同步】** [here-automation](./composio-skills/here-automation/)：透過 Composio／Rube MCP 自動化 Here 的日常操作。
- **【新同步】** [ip2location-automation](./composio-skills/ip2location-automation/)：透過 Composio／Rube MCP 自動化 Ip2location 的日常操作。
- **【新同步】** [ip2location-io-automation](./composio-skills/ip2location-io-automation/)：透過 Composio／Rube MCP 自動化 Ip2location IO 的日常操作。
- **【新同步】** [ip2proxy-automation](./composio-skills/ip2proxy-automation/)：透過 Composio／Rube MCP 自動化 Ip2proxy 的日常操作。
- **【新同步】** [ip2whois-automation](./composio-skills/ip2whois-automation/)：透過 Composio／Rube MCP 自動化 Ip2whois 的日常操作。
- **【新同步】** [ipdata-co-automation](./composio-skills/ipdata-co-automation/)：透過 Composio／Rube MCP 自動化 Ipdata co 的日常操作。
- **【新同步】** [ipinfo-io-automation](./composio-skills/ipinfo-io-automation/)：透過 Composio／Rube MCP 自動化 Ipinfo IO 的日常操作。
- **【新同步】** [mapulus-automation](./composio-skills/mapulus-automation/)：透過 Composio／Rube MCP 自動化 Mapulus 的日常操作。
- **【新同步】** [opencage-automation](./composio-skills/opencage-automation/)：透過 Composio／Rube MCP 自動化 Opencage 的日常操作。
- **【新同步】** [placekey-automation](./composio-skills/placekey-automation/)：透過 Composio／Rube MCP 自動化 Placekey 的日常操作。
- **【新同步】** [radar-automation](./composio-skills/radar-automation/)：透過 Composio／Rube MCP 自動化 Radar 的日常操作。
- **【新同步】** [stormglass-io-automation](./composio-skills/stormglass-io-automation/)：透過 Composio／Rube MCP 自動化 Stormglass IO 的日常操作。
- **【新同步】** [tomtom-automation](./composio-skills/tomtom-automation/)：透過 Composio／Rube MCP 自動化 Tomtom 的日常操作。
- **【新同步】** [yandex-automation](./composio-skills/yandex-automation/)：透過 Composio／Rube MCP 自動化 Yandex 的日常操作。

#### 資安、驗證與基礎工具

- **【新同步】** [bitwarden-automation](./composio-skills/bitwarden-automation/)：透過 Composio／Rube MCP 自動化 Bitwarden 的日常操作。
- **【新同步】** [bouncer-automation](./composio-skills/bouncer-automation/)：透過 Composio／Rube MCP 自動化 Bouncer 的日常操作。
- **【新同步】** [clearout-automation](./composio-skills/clearout-automation/)：透過 Composio／Rube MCP 自動化 Clearout 的日常操作。
- **【新同步】** [control-d-automation](./composio-skills/control-d-automation/)：透過 Composio／Rube MCP 自動化 Control D 的日常操作。
- **【新同步】** [cutt-ly-automation](./composio-skills/cutt-ly-automation/)：透過 Composio／Rube MCP 自動化 Cutt Ly 的日常操作。
- **【新同步】** [digicert-automation](./composio-skills/digicert-automation/)：透過 Composio／Rube MCP 自動化 Digicert 的日常操作。
- **【新同步】** [dnsfilter-automation](./composio-skills/dnsfilter-automation/)：透過 Composio／Rube MCP 自動化 Dnsfilter 的日常操作。
- **【新同步】** [dock-certs-automation](./composio-skills/dock-certs-automation/)：透過 Composio／Rube MCP 自動化 Dock Certs 的日常操作。
- **【新同步】** [doppler-secretops-automation](./composio-skills/doppler-secretops-automation/)：透過 Composio／Rube MCP 自動化 Doppler Secretops 的日常操作。
- **【新同步】** [fraudlabs-pro-automation](./composio-skills/fraudlabs-pro-automation/)：透過 Composio／Rube MCP 自動化 Fraudlabs Pro 的日常操作。
- **【新同步】** [hookdeck-automation](./composio-skills/hookdeck-automation/)：透過 Composio／Rube MCP 自動化 Hookdeck 的日常操作。
- **【新同步】** [jumpcloud-automation](./composio-skills/jumpcloud-automation/)：透過 Composio／Rube MCP 自動化 Jumpcloud 的日常操作。
- **【新同步】** [lastpass-automation](./composio-skills/lastpass-automation/)：透過 Composio／Rube MCP 自動化 Lastpass 的日常操作。
- **【新同步】** [listclean-automation](./composio-skills/listclean-automation/)：透過 Composio／Rube MCP 自動化 Listclean 的日常操作。
- **【新同步】** [nango-automation](./composio-skills/nango-automation/)：透過 Composio／Rube MCP 自動化 Nango 的日常操作。
- **【新同步】** [neutrino-automation](./composio-skills/neutrino-automation/)：透過 Composio／Rube MCP 自動化 Neutrino 的日常操作。
- **【新同步】** [neverbounce-automation](./composio-skills/neverbounce-automation/)：透過 Composio／Rube MCP 自動化 Neverbounce 的日常操作。
- **【新同步】** [nextdns-automation](./composio-skills/nextdns-automation/)：透過 Composio／Rube MCP 自動化 Nextdns 的日常操作。
- **【新同步】** [passslot-automation](./composio-skills/passslot-automation/)：透過 Composio／Rube MCP 自動化 Passslot 的日常操作。
- **【新同步】** [postgrid-verify-automation](./composio-skills/postgrid-verify-automation/)：透過 Composio／Rube MCP 自動化 Postgrid Verify 的日常操作。
- **【新同步】** [securitytrails-automation](./composio-skills/securitytrails-automation/)：透過 Composio／Rube MCP 自動化 Securitytrails 的日常操作。
- **【新同步】** [short-io-automation](./composio-skills/short-io-automation/)：透過 Composio／Rube MCP 自動化 Short IO 的日常操作。
- **【新同步】** [short-menu-automation](./composio-skills/short-menu-automation/)：透過 Composio／Rube MCP 自動化 Short Menu 的日常操作。
- **【新同步】** [shorten-rest-automation](./composio-skills/shorten-rest-automation/)：透過 Composio／Rube MCP 自動化 Shorten Rest 的日常操作。
- **【新同步】** [sslmate-cert-spotter-api-automation](./composio-skills/sslmate-cert-spotter-api-automation/)：透過 Composio／Rube MCP 自動化 Sslmate Cert Spotter API 的日常操作。
- **【新同步】** [svix-automation](./composio-skills/svix-automation/)：透過 Composio／Rube MCP 自動化 Svix 的日常操作。
- **【新同步】** [tinyurl-automation](./composio-skills/tinyurl-automation/)：透過 Composio／Rube MCP 自動化 Tinyurl 的日常操作。
- **【新同步】** [twocaptcha-automation](./composio-skills/twocaptcha-automation/)：透過 Composio／Rube MCP 自動化 Twocaptcha 的日常操作。
- **【新同步】** [virustotal-automation](./composio-skills/virustotal-automation/)：透過 Composio／Rube MCP 自動化 Virustotal 的日常操作。
- **【新同步】** [zerobounce-automation](./composio-skills/zerobounce-automation/)：透過 Composio／Rube MCP 自動化 Zerobounce 的日常操作。

#### 其他應用自動化

- **【新同步】** [-21risk-automation](./composio-skills/-21risk-automation/)：透過 Composio／Rube MCP 自動化 21risk 的日常操作。
- **【新同步】** [ably-automation](./composio-skills/ably-automation/)：透過 Composio／Rube MCP 自動化 Ably 的日常操作。
- **【新同步】** [abuselpdb-automation](./composio-skills/abuselpdb-automation/)：透過 Composio／Rube MCP 自動化 Abuselpdb 的日常操作。
- **【新同步】** [acculynx-automation](./composio-skills/acculynx-automation/)：透過 Composio／Rube MCP 自動化 Acculynx 的日常操作。
- **【新同步】** [addresszen-automation](./composio-skills/addresszen-automation/)：透過 Composio／Rube MCP 自動化 Addresszen 的日常操作。
- **【新同步】** [adrapid-automation](./composio-skills/adrapid-automation/)：透過 Composio／Rube MCP 自動化 Adrapid 的日常操作。
- **【新同步】** [adyntel-automation](./composio-skills/adyntel-automation/)：透過 Composio／Rube MCP 自動化 Adyntel 的日常操作。
- **【新同步】** [agility-cms-automation](./composio-skills/agility-cms-automation/)：透過 Composio／Rube MCP 自動化 Agility CMS 的日常操作。
- **【新同步】** [aivoov-automation](./composio-skills/aivoov-automation/)：透過 Composio／Rube MCP 自動化 Aivoov 的日常操作。
- **【新同步】** [anonyflow-automation](./composio-skills/anonyflow-automation/)：透過 Composio／Rube MCP 自動化 Anonyflow 的日常操作。
- **【新同步】** [apaleo-automation](./composio-skills/apaleo-automation/)：透過 Composio／Rube MCP 自動化 Apaleo 的日常操作。
- **【新同步】** [apex27-automation](./composio-skills/apex27-automation/)：透過 Composio／Rube MCP 自動化 Apex27 的日常操作。
- **【新同步】** [api-bible-automation](./composio-skills/api-bible-automation/)：透過 Composio／Rube MCP 自動化 API Bible 的日常操作。
- **【新同步】** [api-labz-automation](./composio-skills/api-labz-automation/)：透過 Composio／Rube MCP 自動化 API Labz 的日常操作。
- **【新同步】** [api-ninjas-automation](./composio-skills/api-ninjas-automation/)：透過 Composio／Rube MCP 自動化 API Ninjas 的日常操作。
- **【新同步】** [apilio-automation](./composio-skills/apilio-automation/)：透過 Composio／Rube MCP 自動化 Apilio 的日常操作。
- **【新同步】** [apitemplate-io-automation](./composio-skills/apitemplate-io-automation/)：透過 Composio／Rube MCP 自動化 Apitemplate IO 的日常操作。
- **【新同步】** [apiverve-automation](./composio-skills/apiverve-automation/)：透過 Composio／Rube MCP 自動化 Apiverve 的日常操作。
- **【新同步】** [appdrag-automation](./composio-skills/appdrag-automation/)：透過 Composio／Rube MCP 自動化 Appdrag 的日常操作。
- **【新同步】** [aryn-automation](./composio-skills/aryn-automation/)：透過 Composio／Rube MCP 自動化 Aryn 的日常操作。
- **【新同步】** [ascora-automation](./composio-skills/ascora-automation/)：透過 Composio／Rube MCP 自動化 Ascora 的日常操作。
- **【新同步】** [autom-automation](./composio-skills/autom-automation/)：透過 Composio／Rube MCP 自動化 Autom 的日常操作。
- **【新同步】** [axonaut-automation](./composio-skills/axonaut-automation/)：透過 Composio／Rube MCP 自動化 Axonaut 的日常操作。
- **【新同步】** [bart-automation](./composio-skills/bart-automation/)：透過 Composio／Rube MCP 自動化 Bart 的日常操作。
- **【新同步】** [basin-automation](./composio-skills/basin-automation/)：透過 Composio／Rube MCP 自動化 Basin 的日常操作。
- **【新同步】** [beaconstac-automation](./composio-skills/beaconstac-automation/)：透過 Composio／Rube MCP 自動化 Beaconstac 的日常操作。
- **【新同步】** [beamer-automation](./composio-skills/beamer-automation/)：透過 Composio／Rube MCP 自動化 Beamer 的日常操作。
- **【新同步】** [big-data-cloud-automation](./composio-skills/big-data-cloud-automation/)：透過 Composio／Rube MCP 自動化 Big Data Cloud 的日常操作。
- **【新同步】** [bigpicture-io-automation](./composio-skills/bigpicture-io-automation/)：透過 Composio／Rube MCP 自動化 Bigpicture IO 的日常操作。
- **【新同步】** [bitquery-automation](./composio-skills/bitquery-automation/)：透過 Composio／Rube MCP 自動化 Bitquery 的日常操作。
- **【新同步】** [blackbaud-automation](./composio-skills/blackbaud-automation/)：透過 Composio／Rube MCP 自動化 Blackbaud 的日常操作。
- **【新同步】** [bolna-automation](./composio-skills/bolna-automation/)：透過 Composio／Rube MCP 自動化 Bolna 的日常操作。
- **【新同步】** [bolt-iot-automation](./composio-skills/bolt-iot-automation/)：透過 Composio／Rube MCP 自動化 Bolt Iot 的日常操作。
- **【新同步】** [borneo-automation](./composio-skills/borneo-automation/)：透過 Composio／Rube MCP 自動化 Borneo 的日常操作。
- **【新同步】** [breeze-automation](./composio-skills/breeze-automation/)：透過 Composio／Rube MCP 自動化 Breeze 的日常操作。
- **【新同步】** [brilliant-directories-automation](./composio-skills/brilliant-directories-automation/)：透過 Composio／Rube MCP 自動化 Brilliant Directories 的日常操作。
- **【新同步】** [bubble-automation](./composio-skills/bubble-automation/)：透過 Composio／Rube MCP 自動化 Bubble 的日常操作。
- **【新同步】** [cabinpanda-automation](./composio-skills/cabinpanda-automation/)：透過 Composio／Rube MCP 自動化 Cabinpanda 的日常操作。
- **【新同步】** [callerapi-automation](./composio-skills/callerapi-automation/)：透過 Composio／Rube MCP 自動化 Callerapi 的日常操作。
- **【新同步】** [chaser-automation](./composio-skills/chaser-automation/)：透過 Composio／Rube MCP 自動化 Chaser 的日常操作。
- **【新同步】** [cincopa-automation](./composio-skills/cincopa-automation/)：透過 Composio／Rube MCP 自動化 Cincopa 的日常操作。
- **【新同步】** [cloudpress-automation](./composio-skills/cloudpress-automation/)：透過 Composio／Rube MCP 自動化 Cloudpress 的日常操作。
- **【新同步】** [coassemble-automation](./composio-skills/coassemble-automation/)：透過 Composio／Rube MCP 自動化 Coassemble 的日常操作。
- **【新同步】** [codereadr-automation](./composio-skills/codereadr-automation/)：透過 Composio／Rube MCP 自動化 Codereadr 的日常操作。
- **【新同步】** [coinranking-automation](./composio-skills/coinranking-automation/)：透過 Composio／Rube MCP 自動化 Coinranking 的日常操作。
- **【新同步】** [conversion-tools-automation](./composio-skills/conversion-tools-automation/)：透過 Composio／Rube MCP 自動化 Conversion Tools 的日常操作。
- **【新同步】** [conveyor-automation](./composio-skills/conveyor-automation/)：透過 Composio／Rube MCP 自動化 Conveyor 的日常操作。
- **【新同步】** [corrently-automation](./composio-skills/corrently-automation/)：透過 Composio／Rube MCP 自動化 Corrently 的日常操作。
- **【新同步】** [countdown-api-automation](./composio-skills/countdown-api-automation/)：透過 Composio／Rube MCP 自動化 Countdown API 的日常操作。
- **【新同步】** [crowdin-automation](./composio-skills/crowdin-automation/)：透過 Composio／Rube MCP 自動化 Crowdin 的日常操作。
- **【新同步】** [curated-automation](./composio-skills/curated-automation/)：透過 Composio／Rube MCP 自動化 Curated 的日常操作。
- **【新同步】** [currents-api-automation](./composio-skills/currents-api-automation/)：透過 Composio／Rube MCP 自動化 Currents API 的日常操作。
- **【新同步】** [customjs-automation](./composio-skills/customjs-automation/)：透過 Composio／Rube MCP 自動化 Customjs 的日常操作。
- **【新同步】** [dadata-ru-automation](./composio-skills/dadata-ru-automation/)：透過 Composio／Rube MCP 自動化 Dadata Ru 的日常操作。
- **【新同步】** [dotsimple-automation](./composio-skills/dotsimple-automation/)：透過 Composio／Rube MCP 自動化 Dotsimple 的日常操作。
- **【新同步】** [dovetail-automation](./composio-skills/dovetail-automation/)：透過 Composio／Rube MCP 自動化 Dovetail 的日常操作。
- **【新同步】** [dripcel-automation](./composio-skills/dripcel-automation/)：透過 Composio／Rube MCP 自動化 Dripcel 的日常操作。
- **【新同步】** [dromo-automation](./composio-skills/dromo-automation/)：透過 Composio／Rube MCP 自動化 Dromo 的日常操作。
- **【新同步】** [echtpost-automation](./composio-skills/echtpost-automation/)：透過 Composio／Rube MCP 自動化 Echtpost 的日常操作。
- **【新同步】** [emelia-automation](./composio-skills/emelia-automation/)：透過 Composio／Rube MCP 自動化 Emelia 的日常操作。
- **【新同步】** [evenium-automation](./composio-skills/evenium-automation/)：透過 Composio／Rube MCP 自動化 Evenium 的日常操作。
- **【新同步】** [expofp-automation](./composio-skills/expofp-automation/)：透過 Composio／Rube MCP 自動化 Expofp 的日常操作。
- **【新同步】** [faceup-automation](./composio-skills/faceup-automation/)：透過 Composio／Rube MCP 自動化 Faceup 的日常操作。
- **【新同步】** [felt-automation](./composio-skills/felt-automation/)：透過 Composio／Rube MCP 自動化 Felt 的日常操作。
- **【新同步】** [fingertip-automation](./composio-skills/fingertip-automation/)：透過 Composio／Rube MCP 自動化 Fingertip 的日常操作。
- **【新同步】** [gagelist-automation](./composio-skills/gagelist-automation/)：透過 Composio／Rube MCP 自動化 Gagelist 的日常操作。
- **【新同步】** [griptape-automation](./composio-skills/griptape-automation/)：透過 Composio／Rube MCP 自動化 Griptape 的日常操作。
- **【新同步】** [highergov-automation](./composio-skills/highergov-automation/)：透過 Composio／Rube MCP 自動化 Highergov 的日常操作。
- **【新同步】** [hotspotsystem-automation](./composio-skills/hotspotsystem-automation/)：透過 Composio／Rube MCP 自動化 Hotspotsystem 的日常操作。
- **【新同步】** [hystruct-automation](./composio-skills/hystruct-automation/)：透過 Composio／Rube MCP 自動化 Hystruct 的日常操作。
- **【新同步】** [idea-scale-automation](./composio-skills/idea-scale-automation/)：透過 Composio／Rube MCP 自動化 Idea Scale 的日常操作。
- **【新同步】** [identitycheck-automation](./composio-skills/identitycheck-automation/)：透過 Composio／Rube MCP 自動化 Identitycheck 的日常操作。
- **【新同步】** [influxdb-cloud-automation](./composio-skills/influxdb-cloud-automation/)：透過 Composio／Rube MCP 自動化 Influxdb Cloud 的日常操作。
- **【新同步】** [intelliprint-automation](./composio-skills/intelliprint-automation/)：透過 Composio／Rube MCP 自動化 Intelliprint 的日常操作。
- **【新同步】** [interzoid-automation](./composio-skills/interzoid-automation/)：透過 Composio／Rube MCP 自動化 Interzoid 的日常操作。
- **【新同步】** [kit-automation](./composio-skills/kit-automation/)：透過 Composio／Rube MCP 自動化 Kit 的日常操作。
- **【新同步】** [l2s-automation](./composio-skills/l2s-automation/)：透過 Composio／Rube MCP 自動化 L2s 的日常操作。
- **【新同步】** [labs64-netlicensing-automation](./composio-skills/labs64-netlicensing-automation/)：透過 Composio／Rube MCP 自動化 Labs64 Netlicensing 的日常操作。
- **【新同步】** [linkhut-automation](./composio-skills/linkhut-automation/)：透過 Composio／Rube MCP 自動化 Linkhut 的日常操作。
- **【新同步】** [linkup-automation](./composio-skills/linkup-automation/)：透過 Composio／Rube MCP 自動化 Linkup 的日常操作。
- **【新同步】** [listennotes-automation](./composio-skills/listennotes-automation/)：透過 Composio／Rube MCP 自動化 Listennotes 的日常操作。
- **【新同步】** [lmnt-automation](./composio-skills/lmnt-automation/)：透過 Composio／Rube MCP 自動化 Lmnt 的日常操作。
- **【新同步】** [magnetic-automation](./composio-skills/magnetic-automation/)：透過 Composio／Rube MCP 自動化 Magnetic 的日常操作。
- **【新同步】** [mboum-automation](./composio-skills/mboum-automation/)：透過 Composio／Rube MCP 自動化 Mboum 的日常操作。
- **【新同步】** [melo-automation](./composio-skills/melo-automation/)：透過 Composio／Rube MCP 自動化 Melo 的日常操作。
- **【新同步】** [memberspot-automation](./composio-skills/memberspot-automation/)：透過 Composio／Rube MCP 自動化 Memberspot 的日常操作。
- **【新同步】** [memberstack-automation](./composio-skills/memberstack-automation/)：透過 Composio／Rube MCP 自動化 Memberstack 的日常操作。
- **【新同步】** [membervault-automation](./composio-skills/membervault-automation/)：透過 Composio／Rube MCP 自動化 Membervault 的日常操作。
- **【新同步】** [moxie-automation](./composio-skills/moxie-automation/)：透過 Composio／Rube MCP 自動化 Moxie 的日常操作。
- **【新同步】** [ncscale-automation](./composio-skills/ncscale-automation/)：透過 Composio／Rube MCP 自動化 Ncscale 的日常操作。
- **【新同步】** [needle-automation](./composio-skills/needle-automation/)：透過 Composio／Rube MCP 自動化 Needle 的日常操作。
- **【新同步】** [onepage-automation](./composio-skills/onepage-automation/)：透過 Composio／Rube MCP 自動化 Onepage 的日常操作。
- **【新同步】** [owl-protocol-automation](./composio-skills/owl-protocol-automation/)：透過 Composio／Rube MCP 自動化 Owl Protocol 的日常操作。
- **【新同步】** [page-x-automation](./composio-skills/page-x-automation/)：透過 Composio／Rube MCP 自動化 Page X 的日常操作。
- **【新同步】** [paradym-automation](./composio-skills/paradym-automation/)：透過 Composio／Rube MCP 自動化 Paradym 的日常操作。
- **【新同步】** [parallel-automation](./composio-skills/parallel-automation/)：透過 Composio／Rube MCP 自動化 Parallel 的日常操作。
- **【新同步】** [parma-automation](./composio-skills/parma-automation/)：透過 Composio／Rube MCP 自動化 Parma 的日常操作。
- **【新同步】** [passcreator-automation](./composio-skills/passcreator-automation/)：透過 Composio／Rube MCP 自動化 Passcreator 的日常操作。
- **【新同步】** [perigon-automation](./composio-skills/perigon-automation/)：透過 Composio／Rube MCP 自動化 Perigon 的日常操作。
- **【新同步】** [piggy-automation](./composio-skills/piggy-automation/)：透過 Composio／Rube MCP 自動化 Piggy 的日常操作。
- **【新同步】** [piloterr-automation](./composio-skills/piloterr-automation/)：透過 Composio／Rube MCP 自動化 Piloterr 的日常操作。
- **【新同步】** [plasmic-automation](./composio-skills/plasmic-automation/)：透過 Composio／Rube MCP 自動化 Plasmic 的日常操作。
- **【新同步】** [postgrid-automation](./composio-skills/postgrid-automation/)：透過 Composio／Rube MCP 自動化 Postgrid 的日常操作。
- **【新同步】** [procfu-automation](./composio-skills/procfu-automation/)：透過 Composio／Rube MCP 自動化 Procfu 的日常操作。
- **【新同步】** [proofly-automation](./composio-skills/proofly-automation/)：透過 Composio／Rube MCP 自動化 Proofly 的日常操作。
- **【新同步】** [qualaroo-automation](./composio-skills/qualaroo-automation/)：透過 Composio／Rube MCP 自動化 Qualaroo 的日常操作。
- **【新同步】** [rafflys-automation](./composio-skills/rafflys-automation/)：透過 Composio／Rube MCP 自動化 Rafflys 的日常操作。
- **【新同步】** [realphonevalidation-automation](./composio-skills/realphonevalidation-automation/)：透過 Composio／Rube MCP 自動化 Realphonevalidation 的日常操作。
- **【新同步】** [remote-retrieval-automation](./composio-skills/remote-retrieval-automation/)：透過 Composio／Rube MCP 自動化 Remote Retrieval 的日常操作。
- **【新同步】** [repairshopr-automation](./composio-skills/repairshopr-automation/)：透過 Composio／Rube MCP 自動化 Repairshopr 的日常操作。
- **【新同步】** [rkvst-automation](./composio-skills/rkvst-automation/)：透過 Composio／Rube MCP 自動化 Rkvst 的日常操作。
- **【新同步】** [safetyculture-automation](./composio-skills/safetyculture-automation/)：透過 Composio／Rube MCP 自動化 Safetyculture 的日常操作。
- **【新同步】** [sensibo-automation](./composio-skills/sensibo-automation/)：透過 Composio／Rube MCP 自動化 Sensibo 的日常操作。
- **【新同步】** [seqera-automation](./composio-skills/seqera-automation/)：透過 Composio／Rube MCP 自動化 Seqera 的日常操作。
- **【新同步】** [servicem8-automation](./composio-skills/servicem8-automation/)：透過 Composio／Rube MCP 自動化 Servicem8 的日常操作。
- **【新同步】** [skyfire-automation](./composio-skills/skyfire-automation/)：透過 Composio／Rube MCP 自動化 Skyfire 的日常操作。
- **【新同步】** [spondyr-automation](./composio-skills/spondyr-automation/)：透過 Composio／Rube MCP 自動化 Spondyr 的日常操作。
- **【新同步】** [stack-exchange-automation](./composio-skills/stack-exchange-automation/)：透過 Composio／Rube MCP 自動化 Stack Exchange 的日常操作。
- **【新同步】** [teltel-automation](./composio-skills/teltel-automation/)：透過 Composio／Rube MCP 自動化 Teltel 的日常操作。
- **【新同步】** [test-app-automation](./composio-skills/test-app-automation/)：透過 Composio／Rube MCP 自動化 Test App 的日常操作。
- **【新同步】** [tpscheck-automation](./composio-skills/tpscheck-automation/)：透過 Composio／Rube MCP 自動化 Tpscheck 的日常操作。
- **【新同步】** [triggercmd-automation](./composio-skills/triggercmd-automation/)：透過 Composio／Rube MCP 自動化 Triggercmd 的日常操作。
- **【新同步】** [u301-automation](./composio-skills/u301-automation/)：透過 Composio／Rube MCP 自動化 U301 的日常操作。
- **【新同步】** [unione-automation](./composio-skills/unione-automation/)：透過 Composio／Rube MCP 自動化 Unione 的日常操作。
- **【新同步】** [veriphone-automation](./composio-skills/veriphone-automation/)：透過 Composio／Rube MCP 自動化 Veriphone 的日常操作。
- **【新同步】** [vestaboard-automation](./composio-skills/vestaboard-automation/)：透過 Composio／Rube MCP 自動化 Vestaboard 的日常操作。
- **【新同步】** [wachete-automation](./composio-skills/wachete-automation/)：透過 Composio／Rube MCP 自動化 Wachete 的日常操作。
- **【新同步】** [webvizio-automation](./composio-skills/webvizio-automation/)：透過 Composio／Rube MCP 自動化 Webvizio 的日常操作。
- **【新同步】** [y-gy-automation](./composio-skills/y-gy-automation/)：透過 Composio／Rube MCP 自動化 Y Gy 的日常操作。
- **【新同步】** [zoho-automation](./composio-skills/zoho-automation/)：透過 Composio／Rube MCP 自動化 Zoho 的日常操作。
- **【新同步】** [zoho-desk-automation](./composio-skills/zoho-desk-automation/)：透過 Composio／Rube MCP 自動化 Zoho Desk 的日常操作。
- **【新同步】** [zoho_desk-automation](./composio-skills/zoho_desk-automation/)：透過 Composio／Rube MCP 自動化 Zoho Desk 的日常操作。

本區共 832 個 Composio Skill。

---

## 安雅專屬自訂 Skills

這裡預留給安雅之後自己新增的 Skill。選好上面的現成技能後，也可以把常用流程做成專屬版本。

- （待新增）`your-skill-name`：一句話說明這個技能要幫你完成什麼。

新增完成後，把資料夾放進倉庫根目錄，並在本節補上一行中文說明即可。

## 如何新增自己的 Skill

1. 複製 [`template-skill/`](./template-skill/)，或依照 [`skill-creator/`](./skill-creator/) 的結構建立資料夾。
2. 資料夾名稱使用小寫與連字號，例如 `my-custom-skill/`。
3. 在 `SKILL.md` 寫清楚名稱、用途、使用時機、步驟與範例。
4. 先在 Claude.ai 或 Claude Code 實際跑過，再更新本頁目錄。

基本結構：

```
my-custom-skill/
├── SKILL.md
├── scripts/
├── templates/
└── resources/
```

## 授權

本倉庫沿用上游的 Apache License 2.0。個別 Skill 可能另有授權，請查看各資料夾內的說明。

英文原文與上游完整列表請見 [README.en.md](./README.en.md)。
