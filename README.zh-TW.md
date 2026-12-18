<img src="assets/icon.svg" width="96" alt="Game Assistant 圖示">

# Game Assistant 遊戲助理

[English](README.md)

給個人 AI 代理用的遊戲夥伴：Grok Bot、OpenAI Dots、Claude Duet、Meta Muse、OpenClaw、Hermes Agent。

它不需要 API 金鑰就能讀你真實的遊玩紀錄（Steam、Xbox、PlayStation、Switch），從你的 Game Pass 或 PS Plus 裡挑下一款遊戲、不爆雷地給提示、記住你玩到哪裡，並查即時特價。

這個 repo 只有文字：兩個 skill、一份指示、一份記憶範本。沒有程式，不需要 API 金鑰。

## 功能

- **下一款玩什麼**：依你實際投入時間的遊戲推薦，優先看你的訂閱（Game Pass、PlayStation Plus），每款附通關時數。
- **待玩清單**：排序你手上的遊戲：訂閱即將下架、快破關、早早放棄、還沒玩。
- **不爆雷的劇情**：只講你已經玩到的部分，依成就時間軸判斷進度，不確定時會先問你。
- **三階提示**：方向、做法、完整解答，一次一階，你開口才往下。
- **特價與免費遊戲**：依你的地區和幣別查即時價格，並對照歷史價格。它不會替你購買任何東西。
- **PC 與 Steam Deck 檢查**：官方配備需求對照你的規格，加上 Deck 與 ProtonDB 評級。
- **「我玩到哪了？」**：每款遊戲一份簡短進度紀錄，隔很久回來時幫你回顧。

## 在 Grok 上直接使用

原始的 bot 可以直接用，不用安裝：

**https://x.ai/bot/cDht3giUdrFcPdoS22CZ9**

## 安裝到 Dots、Duet、Muse、OpenClaw 或 Hermes

對你的代理說：

> 幫我安裝 https://github.com/slive777/game-assistant-skills

它會讀 [INSTALL.md](INSTALL.md)，先告訴你要加入什麼，再自己完成設定。代理要能瀏覽網頁、也能自己建立 skill 才行；做不到的話請用下面的手動安裝。

### 手動安裝

skill 採用 [Agent Skills](https://agentskills.io) 格式（`SKILL.md`），skill 安裝工具可以直接讀這個 repo。

| 代理 | 指令 |
|---|---|
| 多數程式開發代理 | `npx skills add slive777/game-assistant-skills` |
| Claude Code | `claude plugin marketplace add slive777/game-assistant-skills`，再 `claude plugin install game-assistant@game-assistant-skills` |
| Hermes Agent | `hermes skills install slive777/game-assistant-skills/skills/game-assistant-workflow`（`game-assistant-getting-started` 再跑一次） |
| OpenClaw | `openclaw skills install git:slive777/game-assistant-skills` |
| 其他 | 把 `skills/` 底下兩個資料夾複製到代理的 skills 資料夾，或把每份 `SKILL.md` 的文字貼進它的 skill 設定 |

這些指令取自各工具的文件，還沒有對這個 repo 實際跑過。

接著把 [bot/instructions.md](bot/instructions.md) 加進代理的指示，[bot/memory.md](bot/memory.md) 加進它的記憶。

### 已測試的平台

| 代理 | 狀態 |
|---|---|
| Grok Bot（xAI） | 這個 bot 建立和使用的地方 |
| OpenAI Dots | 尚未測試 |
| Claude Duet（Anthropic） | 尚未測試 |
| Meta Muse | 尚未測試 |
| OpenClaw | 尚未測試 |
| Hermes Agent | 尚未測試 |

歡迎在 Issues 回報任何一個平台的使用結果。

## 代理需要具備

- **真實的瀏覽器**：Exophase 和部分商店頁面會擋純 HTTP 請求。
- **跨對話保留的記憶**：存你的個人資料和進度紀錄。
- **排程任務**：只有想要特價通知時才需要。

## 你需要做的事

- **只玩 Steam**：把 Steam 個人檔案和「遊戲詳情」設為公開，然後傳個人檔案連結。
- **Xbox、PlayStation、Nintendo 或多平台**：到 [Exophase](https://www.exophase.com/) 註冊、連結帳號、把各平台資料設為公開，然後傳 Exophase 使用者名稱。
- **不想連結任何帳號**：說三款你很愛的遊戲和一款不喜歡的，或傳截圖。

## 隱私與限制

- 助理只在未登入狀態讀公開頁面，不會要求 API 金鑰或密碼，也不會登入你的帳號。
- 完整的 Steam 收藏庫要登入才讀得到，所以它用每年的 Steam Replay 報告、成就、願望清單和近期動態來判斷。
- 它讀的部分頁面沒有官方文件，可能隨時變動。失效時助理會改讀一般頁面，skill 也可能需要更新。
- 自動讀取網站可能受該網站使用條款限制，請自行確認你連結的網站的條款。

## Repo 結構

```
skills/
  game-assistant-workflow/SKILL.md         主流程
  game-assistant-getting-started/SKILL.md  首次設定
bot/
  instructions.md                          bot 的指示
  memory.md                                記憶範本與進度格式
INSTALL.md                                 給代理看的安裝步驟
```

## 授權

[MIT](LICENSE)

本專案與 Valve、Microsoft、Sony、Nintendo、Exophase、xAI 及文中提到的其他公司無關，也未獲其背書。所有商標屬於各自的擁有者。
