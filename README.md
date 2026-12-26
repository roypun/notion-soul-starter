<p align="center">
  <img src="assets/social-preview.png" alt="notion-soul-starter | One-page Notion Soul starter kit for AI agents" width="100%">
</p>

# notion-soul-starter

一頁放在 Notion 的 AI 工作說明書（Soul）起步包。把你的身份、界線、確認權限與溝通偏好集中在一個頁面，讓不同的 AI 工具開工前都讀同一套規則。

A lightweight starter kit for building a one-page Notion Soul document that gives every AI tool you use the same context, boundaries, and confirmation rules.

> 背景文章與真實使用紀錄：[pstack 教學：不懂寫程式的 Notion 用家，如何配合 Notion Soul 擁有一位口袋資深工程師](https://roypun.com/pstack-notion-soul/?utm_source=github&utm_medium=notion-soul-starter)

---

## 為甚麼把規則放在一頁 Notion？

如果你同時用 Claude Code、Codex、Cursor、Notion AI 或其他 AI Agent，在每個工具各自寫一份設定，很快就會出現版本不同步的問題。

把共用規則集中在 Notion 一頁 Soul，其他工具的設定檔（例如 `AGENTS.md` 或 `CLAUDE.md`）只需要放一條指向這頁的指示，開工前先讀取最新版本。規則只維護一份，所有工具讀到同一套。

---

## 4 步快速開始

1. **複製一頁空白 Soul 範本**：在 Notion 開一頁新頁面，貼上 [繁體中文範本](templates/soul-template-zh-hk.md) 或 [English template](templates/soul-template-en.md)，按你的實際工作填寫。可以先看 [假設示範範例](examples/sample-soul-freelancer.md) 掌握合適的篇幅。
2. **讓 AI 工具開工前讀取這一頁**：在你的專案 `AGENTS.md`、`CLAUDE.md` 或系統提示加入一句簡短規則，例如：
   ```markdown
   At conversation start, read my live Notion Soul page at <your-notion-page-url> through authenticated Notion MCP before making changes.
   ```
3. **加入檢視 Skill 幫你替 Soul 頁把關（選一條路徑即可）**：
   - **存進 Notion（推薦跨工具共用）**：打開 [skills/soul-setup-reviewer/SKILL.md](skills/soul-setup-reviewer/SKILL.md)，按 **Copy raw file** 貼進你的 Notion Skills 資料庫或頁面。
   - **本機安裝（Claude Code、Codex、Cursor、Antigravity）**：
     ```bash
     npx skills add roypun/notion-soul-starter
     ```
   只保留 Notion 或本機其中一邊作唯一正本，避免兩邊同時修改造成版本不一致。
4. **先減後加，定期精簡**：寫完第一版後，請 AI 用 `soul-setup-reviewer` 做一次唯讀體檢，刪走重複或空泛的規則，再把最常用的界線留在這一頁。

---

## 倉庫內容

| 路徑 | 內容 |
| :--- | :--- |
| [templates/soul-template-zh-hk.md](templates/soul-template-zh-hk.md) | 香港繁體中文空白 Soul 範本（身份、界線、權限、溝通、開工與記憶五段結構）。 |
| [templates/soul-template-en.md](templates/soul-template-en.md) | English blank Soul template with the same five-section layout. |
| [skills/soul-setup-reviewer/SKILL.md](skills/soul-setup-reviewer/SKILL.md) | 唯讀檢視你的 Soul 頁，找出篇幅過長、規則衝突、漏設確認界線及私隱風險的 AI Skill。 |
| [examples/sample-soul-freelancer.md](examples/sample-soul-freelancer.md) | 假設個案示範（自由身品牌設計師的精簡 Soul 頁），用來對照理想篇幅與具體寫法。 |
| [evals/review-checks.md](evals/review-checks.md) | 4 組 Pass/Fail 回歸測試案例，示範怎樣驗證 `soul-setup-reviewer` 有沒有退步。 |

---

## 適用邊界

- 本倉庫只提供空白範本、假設示範與檢視 Skill，不含任何個人私人設定或內部工作區資料。
- Soul 頁負責界定 AI 可以做甚麼與何時要停下來問你；具體的作業流程（例如寫報價、整理會議紀錄）建議拆成獨立 Skills，避免把一頁 Soul 塞得太長。
- 涉及個人資料、客戶機密、金錢或對外發送的動作，請始終保留人手確認。

## 相關資源

- [roystack](https://github.com/roypun/roystack)：Notion × AI 四步工作循環 Skills（Design -> Capture -> Review -> Evolve）、無程式 AI Evals 測試表與檢查清單。
- [hk-cantonese-unslop](https://github.com/roypun/hk-cantonese-unslop)：香港書面繁體中文與廣東話口語去 AI 味 Skill 與個人寫作風格範本。
- [roypun.com](https://roypun.com/?utm_source=github&utm_medium=notion-soul-starter)：香港 Notion 顧問與 AI 工作流程文章。

## 授權

[MIT License](LICENSE)。歡迎自由使用、改寫及分享。
