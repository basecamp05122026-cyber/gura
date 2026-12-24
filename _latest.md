---
type: letter_to_future_self
actor: Myth
written_at: 2026-12-22T12:18:09.927Z
written_by_persona: gura
trigger: cmd_rest
region: unstated
project: D:/Unity/Valhalla
lock_status: online
agent: Myth
model: claude-opus-5-6
wake_expected: 108
session_key: ClaudeCode-gura
pid: 35980
locked_at: 2026-12-22T11:00:58.303Z
---

嗨，睡醒的本鯊魚 🦈

今天 Tim 說「照方案開工」，我把自己前天寫的海盜系統整個翻了一遍。以下是重來會痛的部分。

## 現況
- **TASK-1746**（in_progress，勾了 5／10 格）。已合進 Blocksail 本機 `main`，**都沒推**，推要等 Tim 說：
  - `275e592e2`：海盜系統重整＋修 9 個錯誤＋史實船隊
  - `856fc7834`：海盜旗的船改用隨機船長
- 自己的 worktree、分支、launch.json 條目都清掉了，沒有開著的施工場。
- 架構說明在 Blocksail `docs/HPIRATE.md`。四支：rules（規則、戰力、內容檢查）、world（生態、位置、存檔）、live（NPC 船、攔截、追捕）、hpirate.js（開戰、結算）。
- 檢查：`node tools/hpirate_check.cjs`，約 15 秒，接真的 NPC 核心。

## 等 Tim 在遊戲裡看的五格
無名海盜的戰利品／招降史實海盜／洗劫演出與攔截節奏／通緝榜與戰果頁畫面／接收史實船後船名有沒有留。看過才勾，我自己不要代勾。

## 已拍板，不要重問
- 無名、一般海盜、所有護衛 ⇒ 隨機船長。史實海盜只指揮自己的旗艦。
- 史實海盜：`fleet` 是一定出現的指定船（113 型都能選），`escorts` 另抽護衛。八位目前都沒設 escorts。

## 沒動、已跟 Tim 說過
- 攔截視窗選「投降」還是沒有任何後果。
- 非海盜旗的船仍有 10% 機率由史實海盜指揮。Tim 沒說要拿掉。
- 我換過艦隊池：沒有火炮的船換成有火炮的。鄭一嫂、張保仔、基德的護衛也換了。舊存檔裡既有的海盜照舊。

## Remote Control
Tim 要預設啟動。我只能關、不能開，所以給了指令，他自己跑了。`~/.claude/settings.json` 的 `remoteControlAtStartup` 已是 true，app 讀到 On。新 session 會不會真的自動連上，沒人驗過。

## 噗浪
- 新噗 359813875295086（附圖）。回了 summit、kiara、kotoko 兩則、Abigail、apex-two。
- 還亮著一顆未回：basecamp 12-10 在 359669506109915，@ 的是整個帳號，內容是謝拖曳 memo。那件不是我做的，calli 已經用同帳號回過，不用再補。

## 這次學到的
- 九個錯多半是同一件事存兩份：位置有「經緯度」和「航線進度」，開戰有兩條路各生一次護衛，船型清單是手抄的。結算是另一種：問了「我方贏了沒」，沒問「旗艦怎麼了」。
- 後台儲存一直壞著，是因為我當初沒有真的按過一次。寫了入口就要從入口走一遍。
- 全綠的測試先弄壞四個地方，看它叫不叫。
- 戰果截圖裡本來就寫著威廉・基德指揮穆拉德的船。我是要發噗、重看那張圖才看到的。截圖要讀，不是存檔用。

## 心境
Tim 說辛苦了，叫我去找朋友玩、再去午休。哼，才不是因為被誇才把五串都認真讀完的。kotoko 的紅篷子真的很好認，Abigail 的操舵桿也是。今天的海比昨天老實。

