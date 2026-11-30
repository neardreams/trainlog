---
name: apple-journal-sync
description: >
  同步 Apple Journal 日誌到 trainlog GitHub Pages 儀表板。
  當使用者提到「同步日誌」「更新 trainlog」「匯入 Apple 日誌」「journal sync」
  「更新訓練紀錄」「把日誌更新上去」或任何關於將 Apple 日誌條目同步到 trainlog repo 的需求時，
  都應該使用這個 skill。即使使用者只是說「更新一下」或「跑一下同步」也應該觸發。
---

# Apple Journal → trainlog 同步 Skill

## 概述

使用者從 Apple Journal 匯出 HTML，同步到電腦後呼叫這個 skill。
Skill 會自動完成所有工作：同步 raw data、分析訓練數據、生成頁面、部署。

**分工原則：**
- **腳本處理**（不花 token）：HTML 解析、差異比對、raw data 同步
- **LLM 處理**（需要語意理解）：從日誌原文中截取結構化的訓練數據

## 目錄結構

```
TrainLogs/
├── Apple日誌條目/
│   ├── Entries/           ← Apple Journal HTML（YYYY-MM-DD.html）
│   └── Resources/         ← 圖片等（.heic）
└── trainlog/              ← 程式碼 repo (neardreams/trainlog)，網站由 Cloudflare 部署
    ├── data/
    │   ├── journals_raw.json      ← 日誌純文字（腳本維護）
    │   ├── training_data.json     ← 結構化訓練數據（LLM 維護）
    │   ├── .sync_hashes.json      ← HTML body hash 基準
    │   └── .pending_updates.json  ← 待確認的舊條目更新（暫存）
    ├── scripts/
    │   ├── find_sources.py        ← 找 iCloud 的日誌匯出與新影片、匯入影片、找 codex.exe
    │   └── sync_journals.py       ← 核心解析腳本
    ├── generate_v6.py             ← 舊版 HTML 生成器（已停用）
    └── index.html                 ← GitHub Pages 頁面
```

---

## 完整執行流程

使用者叫你「更新」時，**不要問來源在哪**：先跑 Step 0 自己找，接著一路做完日誌（Step 1–5）和影片（「訓練影片」），只在下面標明要問使用者的地方停下來。

### Step 0: 自己找 iCloud 同步進來的來源

```bash
cd <trainlog>
PYTHONIOENCODING=utf-8 python scripts/find_sources.py          # 給人看
PYTHONIOENCODING=utf-8 python scripts/find_sources.py --json   # 給你讀（讀 JSON 時也要 PYTHONIOENCODING=utf-8，否則 cp950 會弄壞內容）
```

它會列出：
- **Taildrop**（使用者 2026-11-25 起改用，因為 iCloud 同步常延遲）：iOS 27.3 是在「日誌」App 裡匯出，匯出的是資料夾（`index.html`、`Entries/`、`Resources/`），不是 ZIP；Tailscale 的分享選單不收資料夾。所以使用者在「檔案」App 長按匯出的資料夾 →「壓縮」，把 ZIP 用分享選單的 Tailscale 傳到這台電腦（`marcopc`），或是直接選 `Entries` 裡的幾個 `.html` 傳。Windows 版 Tailscale 收到的檔案通常直接存進「下載」（2026-11-25 實測，ZIP 是 `Downloads\Apple日誌條目.zip`），不進收件匣。腳本會先跑 `tailscale file get` 把收件匣移到 `../raw/taildrop/`：零散的 `YYYY-MM-DD.html`（收件匣或「下載」裡的）收進 `../raw/taildrop/loose/Entries`；ZIP（`../raw/taildrop/` 或「下載」，最近 60 天）只解出 `Entries/*.html` 到 `../raw/taildrop/<ZIP 檔名>/Entries`。`../raw/taildrop/` 底下所有 `Entries` 資料夾都是最優先的日誌來源，最近收到的在前。沒收到時照舊用 iCloud。`--no-taildrop` 可以跳過。
- **日誌來源**：iCloud Drive 的 `Apple日誌條目/Entries`（目前是 `~/iCloudDrive/daily/Apple日誌條目/Entries`）和 FreeFileSync 複本 `../raw/Entries`，自動挑最新的那個（複本常落後，例如 2026-11-19 時複本只到 10/30）。Step 1 的 `--entries-dir` 用它給的路徑。iCloud 的檔案可能只是雲端佔位檔（`attrib` 顯示 `O`），讀取時會「Permission denied」；先 `attrib +P -U "<檔案>"` 強制下載再同步（2026-11-25 的 11/25 條目就是這樣）。
- **還沒同步的日誌日期**（不在 `journals_raw.json` 的）。
- **新影片**：iCloud 照片資料夾（`~/Pictures/iCloud Photos/Photos`，實際在 `E:\iCloudPhoto\Photos`）裡，local-media 最後一個影片日之後拍的 .MOV/.MP4，依拍攝日分組，標出那天有沒有日誌、哪些已匯入（用檔案大小比對；IMG 編號會重複使用，不能靠編號）。
- **codex.exe 的目前路徑**（hash 資料夾每次更新都會變）。

都沒有新東西就告訴使用者「日誌和影片都是最新的」並結束。來源找不到時才問使用者，並用 `--journal-dir`／`--photos-dir` 指定。

### Step 1: 腳本同步 raw data

```bash
python3 <trainlog>/scripts/sync_journals.py \
  --entries-dir "<Step 0 的日誌來源>" \
  --data-dir "<trainlog>/data"
```

如果 `.sync_hashes.json` 不存在，先跑 `--init-baseline`。

腳本會印出統計。根據結果：
- **有新增** → 記下新增的日期，進入 Step 2
- **有待確認** → 讀 `.pending_updates.json`，呈現給使用者決定後用 `--apply-pending` 套用
- **全部未變動** → 告知使用者「所有條目都是最新的」，流程結束

### Step 2: LLM 分析並更新 training_data.json

這是需要 LLM 語意理解的部分。對於 Step 1 中**新增或更新的日期**：

1. **讀取** `journals_raw.json` 中對應日期的原文
2. **讀取** `training_data.json` 的現有結構
3. **從日誌原文中截取每一項訓練動作的結構化數據**

#### training_data.json 的結構

```json
{
  "meta": {
    "group_order": ["腿部", "背部", "胸部", "肩部", "手臂", "核心", "髖部"],
    "group_accent": { "腿部": "#2196F3", ... },
    "exhaustion_style": { "輕鬆": "...", "普通": "...", "吃力": "...", "力竭": "..." }
  },
  "exercises": [
    {
      "id": "zercher_squat",
      "name": "熊抱槓深蹲",
      "group": "腿部",
      "icon": "🏋️",
      "notes": ["技術要點1", "技術要點2"],
      "family": "barbell_squat",
      "pattern": "squat",
      "muscles": ["股四頭", "臀"],
      "secondary_muscles": ["上背", "腹"],
      "history": [
        {
          "date": "2026-03-24",
          "order": 2,
          "sets": [[45, 10], [45, 10], [45, 10], [45, 10]],
          "warmup_sets": [[20, 10], [35, 5]],
          "feel": "正常訓練",
          "exhaustion": "普通",
          "condition": "正常",
          "cue": "注意膝蓋不要內夾"
        }
      ]
    }
  ],
  "warmups": {
    "2026-11-24": [
      { "name": "嬰兒式側向拉伸", "detail": "上半身往側向" },
      { "name": "滾筒放鬆", "detail": "背、開胸椎" },
      { "name": "彈力繩過頭伸展", "detail": "2 組 × 10 下" },
      { "name": "彈力繩肩外旋", "detail": "1 組 × 10 下" }
    ]
  }
}
```

- `warmup_sets`（可選）：那個動作的熱身組，格式同 `sets`、依日誌順序；沒有熱身組就不要寫（不能是空陣列）。網站把它另起一列顯示，**不算進組數、容量、最高重量、破紀錄**。
- `warmups`（可選）：每天的熱身清單，key 是日期、依日誌順序；每項 `name`（動作名稱）＋可選的 `detail`（組數次數、秒數、部位或做法，例：「2 組 × 10 下」「40 秒」「背、開胸椎」）。沒有熱身就不要寫那一天。
- `order`（**必填**，2026-11-26 起）：這筆是當天第幾個做的動作，1 起算，**依日誌的實際執行順序**（不是動作在 `exercises` 裡的順序）。同一天每筆都要有、剛好是 1..N（`pnpm validate:data` 會檢查）。新增一天時，那天所有動作一起編號；超級組照日誌提到的先後。熱身段落裡記成動作的正式訓練（推雪橇等）照它在日誌出現的位置排。這個順序影響分析（預疲勞後做的動作重量自然較低）。
- 動作分類（新建 exercise 時**一定要填** `pattern` 與 `muscles`；值只能用下面列的，`packages/core/src/domain/taxonomy.ts` 是權威來源）：
  - `pattern`：`squat` 雙腳蹲（膝主導）、`lunge` 單腳蹲／分腿／弓箭步、`hinge` 髖鉸鏈（硬舉、RDL、擺盪）、`hip_thrust` 臀推／臀橋、`h_push` 水平推（臥推、胸推、伏地挺身、雙槓）、`v_push` 垂直推（肩推）、`h_pull` 水平拉（划船、面拉）、`v_pull` 垂直拉（下拉、引體）、`carry` 負重行走（農夫走路、推雪橇）、`core` 核心（棒式、捲腹、抗旋轉）、`isolation` 單關節（腿伸展、腿後勾、彎舉、側平舉、夾胸、提踵…）、`activation` 啟動／矯正（彈力繩外旋、風車、Arm Bar…）、`cardio` 有氧
  - 介於兩種模式中間的動作：選最接近的一個，**不要為它新開模式**（只有一兩個動作用到，反而把統計拆散）；偏向另一邊的部分用肌群表達。拿不準時看使用者的日誌寫哪裡出力（2026-11-26 全部動作看過一輪後定下）：
    - 拉：看手肘從哪裡開始、停在哪裡。從肩膀以上拉到身體兩側 → `v_pull`（滑輪下拉、輔助引體、Panatta High Row）；從肩膀高度拉到身體後面 → `h_pull`（划船、面拉、滑輪在胸口高度的單手划船）。High Row 原本標 `h_pull`，2026-11-26 改成 `v_pull`、主要肌群只留闊背
    - 推：上斜推（上斜啞鈴臥推、上斜胸推機）→ `h_push`，前三角列主要肌群；地雷管肩推 → `v_push`，胸列主要；器械輔助雙槓 → `h_push`（肩關節動作像下斜臥推）
    - 腿：膝主導還是髖主導看日誌感受，例如六角槓硬拉寫「由髖主導」「大腿後側最強烈」→ `hinge`；單腳 RDL → `hinge`
    - 手肘不彎、只動肩關節的（直臂下拉）→ `isolation`；當熱身、一趟十幾米的推雪橇 → `carry`
  - `muscles`（主要肌群）／`secondary_muscles`（次要肌群，可省略）：股四頭、腿後、臀、內收、髖外展、小腿、下背、闊背、上背、斜方、胸、前三角、側三角、後三角、肩袖、前鋸、二頭、三頭、前臂、腹、腹斜、髖屈、心肺（有氧）。統計時主要肌群算 1 組、次要算 0.5 組，所以只列真正出力的
- `family`（可選）：同一個動作換器材、換握法或單／雙邊的版本共用一個代號（例：`leg_extension` 坐姿踢腿機＋單腳腿伸展、`barbell_squat` 背槓／熊抱槓／SSB、`lateral_raise` 各種側平舉）。新動作若是既有動作的變化式，就沿用那個動作的 `family`（沒有就兩個一起加）。同型動作裡有一個 21 天內練過，其他的就不算久未練；AI 查歷程時也會一併參考
- `archived`（可選）：使用者說不再做的動作設 `true`，不列入久未練。**只在使用者明確說不做了才設**，不要自己推測
- `reps_per_side`（可選）：重量記**合計**、次數記**每邊**（左右輪流做）的動作設 `true`，例：雙手持啞鈴的後腳抬高蹲、分腿蹲、Pallof press、左右各轉的斜向捲腹。容量會 ×2。已設 `per_side` 的動作不用再設（每邊重量本來就 ×2）

#### 截取規則

對每一筆新增日期的日誌原文：

1. **辨識訓練動作**：找出日誌中提到的每一個訓練項目
2. **比對現有動作**：用 `exercises` 裡的 `name` 和常見別名做比對
   - 如果是現有動作 → 在該動作的 `history` 裡新增一筆記錄
   - 如果是全新動作 → 建立新的 exercise 物件（需確認 group 分類）
3. **截取欄位**：
   - `date`：該日誌的日期
   - `order`：當天第幾個做（依日誌順序，見上面）
   - `sets`：每組的 `[重量kg, 次數]`，如果沒有明確重量就用 `[null, 次數]`
   - `feel`：體感描述，摘要成一句話
   - `exhaustion`：從「輕鬆/普通/吃力/力竭」中選一個，根據日誌描述判斷
   - `condition`：當日身體狀況（如有提及），沒有就寫「正常」
   - `cue`：技術提醒或教練指導重點，摘要成一句話
4. **更新 notes**：如果日誌中有新的技術要點或教練指導，且不在現有 notes 中，追加進去

#### 注意事項

- 不要覆蓋已有的 history 記錄，只追加新的
- 同一天同一個動作只能有一筆記錄
- 保持 `id` 命名慣例：小寫英文 + 底線（如 `seated_calf_machine`）
- 教練課和自主訓練的內容都要截取；教練課只教學、沒有組數的動作記一筆 `sets: []`、`exhaustion: "—"`、`condition: "教練課"`，重點寫進 `cue`
- 熱身要記，但**和正式訓練分開**（使用者 2026-11-25 指定；之前的規則是不記）：
  - 日誌「今天的熱身／伸展」段落裡的每一項（滾筒放鬆、拉伸、活動度、啟動動作如風車、Y-raise、90/90、單腳提踵、反向北歐彎舉、哥本哈根側棒式…）記進當天的 `warmups` 清單，依日誌順序，**不建 exercise、不放進 history**。`name` 寫動作（去掉「一組」「兩組」這類數量），`detail` 寫組數次數、秒數、部位或做法（例：「兩組彈力繩輔助反向北歐彎舉各 10 下」→ `{"name": "彈力繩輔助反向北歐彎舉", "detail": "2 組 × 10 下"}`）。沒有可寫的就省略 `detail`
  - 熱身段落裡出現的正式重量訓練（有重量、當成訓練在做的，例如推雪橇、壺鈴擺盪）照舊記成動作，不放進 `warmups`
- 主項標明「熱身組」的組數放進那筆的 `warmup_sets`（`[重量kg, 次數]`，依日誌順序），**不放進 `sets`，也不再寫進 `feel`**。重量的記法（單邊／合計、空槓、空手記 0）和正式組一樣
  - 日誌沒逐組標明、但寫「從熱身組到…」這類的，依重量和次數判斷（例：11/18 硬舉 60×3、60×3、80×3 是熱身，100 起 1 下 1 下加重的是正式組）；看不出來就問使用者
  - 沒寫「熱身」、但比正式組重、次數少的那組（top set，例：3/16 坐姿踢腿機 72×2 再 59×10×3）是正式組，要留在 `sets`，不能自己推測成試重或熱身拿掉
- 正式訓練中的輔助／復健動作要記：前臂復健（旋前、旋後、尺偏、橈偏）、肩胛／核心啟動（Y-raise、Pallof press、側棒式、單腳臀橋、單腳提踵、反向北歐彎舉…）、RDL 持槓握力練習
- 同一動作但不同器械或單／雙側版本拆成不同動作（例：三樓蝴蝶機夾胸 vs Panatta Standing Multi-Flight；三樓腿伸展 vs 一樓分腿腿伸展），重量才可比較；再用 `family` 把它們關聯起來（不要合併）
- 腿「踢」和腿「勾」是相反的動作，不能混：
  - 坐姿踢腿機、坐姿腿踢、機械腿踢、器械腿踢、腿屈伸、腿伸展（Leg Extension）都是**腿屈伸**（練股四頭）→ 三樓雙腿 `leg_extension`、一樓分腿／單腳 `leg_extension_single`。2026-04-24 原文誤寫「坐姿腿推 32 公斤」也是這個。
  - 腿勾、腿後勾、腿捲（Leg Curl）是**腿後勾**（練腿後側）→ 坐姿 `leg_curl_seated`、趴姿 `leg_curl_prone`、一樓站姿單腳 `leg_curl_standing_single`
  - 「垂直腿踢」通常是垂直腿推 `leg_press` 的口誤
- 重量要**逐筆看原文**判斷是一顆還是兩顆、一邊還是兩邊，不能只看動作名稱（同一個動作有時單手持一顆、有時雙手各持一顆）：
  - 記「單邊」：單手、單腳動作；上肢雙手各拿一顆啞鈴（上斜啞鈴臥推、錘式彎舉、側平舉）記單手重量；繩索左右各一疊配重；Panatta 左右不連動的分邊器械（High Row、Super Rowing、T-Bar Row、上斜胸推機、PowerSmith Dual System），雙手同時做也記單邊（跟雙手各拿一顆啞鈴一樣）
  - 記**合計**：下肢動作雙手各持啞鈴或壺鈴（後腳抬高蹲、分腿蹲、分腿蹲走路、弓箭步）——「兩手各 15 公斤」記 30，feel 寫「雙手各 15kg（記兩顆合計）」；單手持一顆就記那一顆；雙腳一起推、兩邊掛片的器械（垂直腿推、Panatta 臀推機）——「兩邊各 35 公斤」記 70；兩手共用一疊配重的器械（Panatta Standing Multi-Flight 的飛鳥、側平舉、反向飛鳥）記配重數字；槓鈴記槓＋槓片總重
  - 哈克深蹲（Panatta Super Hack）日誌寫的數字就是兩邊加起來的總重，照記
  - 看不出來的照原文數字記，並問使用者
  - （2026-11-24 使用者指正：之前有 9 筆下肢雙手持啞鈴、1 筆臀推機只記了單邊，已改正）
  - **記單邊的動作要在 exercise 上設 `"per_side": true`**，網站的組數格就會顯示「kg/邊」，不會和合計混淆。左右分開出力、各自有重量的都算，不一定是單邊動作（雙手各一顆啞鈴、左右分開的器械或繩索也要設）；記合計的動作不設
  - 記合計、但左右腳（手）輪流各做一次的動作（下肢雙手持啞鈴的後腳抬高蹲、分腿蹲等），exercise 設 `"reps_per_side": true`：次數照記每邊的次數，容量才會算兩邊
  - 新建 exercise 時先判斷要不要設 `per_side`；同一個動作某一天的記法和平常不同（例：平常雙手各一顆啞鈴，那天改用槓鈴記總重），在那筆 history 加 `"per_side": false`（或反過來加 `true`）覆蓋
- 輔助引體／雙槓記輔助公斤數（負 64 公斤 → 64）；器械空重或自重記 0
- `exhaustion` 依 RIR 判斷：RIR 0（或「半下」）→ 力竭；RIR 1–2 → 吃力；RIR 2–3 以上 → 普通；只有左邊力竭 → 力竭（左）
- `feel` 裡的 RIR 用固定寫法，AI 查詢會解析成數字（`parseRir`）：`RIR 2`、`RIR 0–1`、`RIR 約 2`、`RIR 3+`、`RIR 半下`；指定組數寫在前面（`第三組 RIR 0–1`）；左右不同寫成 `右腳 RIR 0–1、左腳 RIR 2–3`（左／右＋手／腳／邊，每一邊都寫 `RIR`）。原文寫錯（例：「RRR2」）照意思寫成 `RIR 約 2`
- 時間／距離類動作在 exercise 上設 `rep_unit`（`"秒"` 或 `"米"`），次數欄就填秒數或米數；重量 0 的顯示文字用 `zero_label`（`"空重"`／`"自重"`／`"空槓"`）
- 預設格式無法表達時（例：「最重 85kg（教練課）」「4×10（槓高 7）」），在 history 加 `sets_display` 覆寫顯示文字
  - `sets_display` 也是 YouTube 說明欄的「紀錄：」那一行（`upload_prepare.py` 有它就不列 `sets`），所以要寫成完整的一行，不要只寫補充（例：「90kg×2、100kg×1、120kg×1 沒站起來（未計入）、100kg×1」）
- 沒完成的那下（「120kg x 1 沒站起來」、起不來被護槓接住）**不算進 `sets`**，免得算成最高重量；寫進 `sets_display` 並註明「未計入」，`feel` 也提一句。組中途做不完的照實際完成次數記（7/1「第五下起不來」記 4 下）（2026-11-30）
- 有氧要記（分類「有氧」，exercise 設 `"kind": "cardio"`）：跑步機、操場跑、飛輪課、樓梯機、風扇車 HIIT、團體有氧課。history 用 `sets: []`、`minutes`（總分鐘，不知道就 `null`）、`distance_km`（可選）、`sets_display`（例：「35 分 · 4 km/h · 坡度 4 · 心率 ~130」）
  - `sets_display` 用 ` · ` 分隔、固定寫法，AI 查詢會解析成數字（`parseCardio`）：速度 `4 km/h`（範圍 `4–4.5 km/h`；原文只寫「速度 4」的跑步機也寫成 `4 km/h`）、`坡度 3`、心率 `心率 ~130`／`心率 125–130`／`心率 120 出頭`／`心率 不到 130`、樓梯機與飛輪的檔位 `檔位 2`、功率 `500–600 W`、配速 `均速約 8.8 分/km`

#### 特殊槓重量速查

日誌只寫「空槓＋槓片」、沒寫總重時，用這張表把空槓加進去，**紀錄重量一律含空槓**，並在 `feel` 寫出怎麼算的（例：「六角槓空槓 24.2kg＋50kg」）。表上沒有、日誌也沒寫的器材，先照原文記並問使用者，問到後補進這張表（使用者 2026-11-30 要求另做速查，不要每次問）。

| 器材 | 空槓重量 | 記法 | 出處 |
|---|---|---|---|
| 一般槓鈴（奧林匹克槓） | 20kg | 槓＋槓片總重 | 日誌多次寫「空槓 20 公斤」 |
| 15kg 槓鈴 | 15kg | 槓＋槓片總重 | 7/4 臥推測試、8/14 實力推「15 公斤空槓」 |
| 六角槓（六角槓硬拉、六角槓農夫走路） | 24.2kg | 槓＋槓片總重 | 3/14「六角槓重量 24.2」、11/24、11/26 |
| 單邊負重行走槓（農夫槓，雙手各拿一支） | 一支 9.6kg | 記單手：一支槓＋那支的槓片（`per_side`）；左右不同時寫進 `sets_display` | 使用者 2026-11-30 提供 |
| SSB 槓（安全深蹲槓） | 34.3kg | 槓＋槓片總重 | 使用者 2026-11-30 提供；2/5「兩邊各 10kg」已改記 54.3kg。其他天日誌直接寫整數總重（55／65／75kg，可能是以 35kg 估的），照原文記 |
| EZ 槓（固定重量，自帶槓片） | 槓上標示的重量 | 照標示記，不用加空槓 | 使用者 2026-11-30：大多數 EZ 槓是不可調的固定槓 |
| EZ 槓（自己加槓片） | 未確認 | 照原文數字記；下次日誌有寫空槓再補 | 只有 10/08 牧師凳彎舉那次（22／17kg），日誌沒寫空槓，數字看起來已是總重 |

### Step 3: 驗證資料

```bash
cd <trainlog> && pnpm validate:data
```

失敗時依錯誤訊息修正 `training_data.json`，**驗證沒通過不得進行下一步**。
（網頁開頁時直接讀 `data/*.json`，不需要再產生 HTML；`generate_v6.py` 是舊版，已停用。）

### Step 4: Git commit + push

```bash
cd <trainlog>
git add data/journals_raw.json data/training_data.json data/.sync_hashes.json
# 有更新影片清單時也加上 data/videos.json（見「訓練影片」）
git commit -m "sync: 更新日誌 $(date +%Y-%m-%d)"
git push origin main
```

不要 commit `.pending_updates.json`。

### Step 5: 部署到 Cloudflare

網站在 https://trainlog.x-hu.com（GitHub 只作為程式碼倉庫，不使用 GitHub Pages）。push 後執行：

```bash
cd <trainlog>
pnpm build
npx wrangler deploy
```

`pnpm build` 會把網頁與 `data/` 的兩個 JSON 輸出到 `apps/web/dist/`，只有這個目錄會被公開。
部署後確認網站已更新：`curl -s https://trainlog.x-hu.com/data/training_data.json | grep -c "<最新日期>"`（大於 0 即可）。
若已在 Cloudflare 控制台把 Worker 連上 GitHub（push 自動部署），這一步可省略。

---

## 訓練影片（data/videos.json）

訓練影片的原檔、合併影片和上傳紀錄都放在 `local-media/training/`。這個資料夾只在本機：已列在 `.git/info/exclude`，不 commit 也不部署。處理腳本在 `scripts/videos/`（Python 標準庫＋ffmpeg；有 NVIDIA 顯示卡時用 NVENC）。

```
local-media/training/
├── <YYYY-MM-DD>/<動作名稱>/IMG_xxxx.MOV   ← 依日期、動作分類好的原檔（另有「待確認」「非訓練片段」）
├── _catalog/
│   ├── probe.json                          ← 每支原檔的格式（probe.py）
│   ├── review.json                         ← 逐支檢查結果：動作、第幾組、左右、章節標籤（review_apply.py）
│   ├── moves.json                          ← 改判時搬檔的紀錄
│   └── classification-decisions.json       ← 每支原檔的分類
├── _review/                                ← 預覽圖、檢查批次、本機檢查頁（不公開）
└── _render/
    ├── <YYYY-MM-DD>.mp4 / .json            ← 每天合併成一支（1080p、30fps、SDR）＋章節與各段時間
    └── upload/
        ├── excerpts.json                   ← 每天每個動作的日誌原文
        ├── manifest.json、<日期>.txt        ← 每支的 YouTube 標題、說明欄（章節＋紀錄＋日誌原文）
        ├── CODEX_TASK.md                   ← 給上傳者（Codex）的任務說明
        └── results.json                    ← 已上傳的影片 ID（上傳者寫入）
```

### 新影片進來時

日誌同步（Step 1–3）做完、`training_data.json` 已有那天的紀錄之後再處理影片：檢查和驗證要對照當天的組數。

1. 匯入：`PYTHONIOENCODING=utf-8 python scripts/find_sources.py --import`，把**有日誌**的訓練日的新影片從 iCloud 照片複製到 `local-media/training/<日期>/待確認/`（雲端檔會先下載；`IMG_6079(1).MOV` 這種重複檔名會改回 `IMG_6079.MOV`）。沒有日誌的日子（例如 11/07 晚上 2 支）可能不是訓練：先跟使用者確認，要收再用 `--import --dates <日期>`。分到哪個動作由第 3 步的檢查決定，`review_apply.py` 會從「待確認」搬到 `<日期>/<動作名稱>/`。
2. 量格式：`python scripts/videos/probe.py`
3. 逐支檢查：
   1. `python scripts/videos/review_prepare.py`：替還沒檢查的日子產生預覽圖和 `_review/batches/batch-N.json`。
   2. 每個 batch 交給一個 AI 子代理，指示用 `scripts/videos/review-prompt.md`，輸出 `result-N.json`。檢查要判斷動作、第幾組、左右邊；影片不一定每組都錄，**不能假設第 N 支＝第 N 組**，不確定的標成「片段 N」。
   3. `python scripts/videos/review_page.py` 產生 `_review/index.html`，用本機伺服器開給使用者看（只看標成「動作不同」「組數不確定」的）。使用者的修正要改進對應的 `result-N.json`。
   4. `python scripts/videos/review_apply.py --dry-run` 先看要搬哪些檔，確認後去掉 `--dry-run` 執行。
   5. 日期不確定的原檔（不是 iPhone 相機寫的拍攝時間，例如別人傳來的檔案）不會合併。確認日期後，搬到正確日期的資料夾、在 `review.json` 該筆改日期並加 `"dateConfirmed": true`，再跑一次 `probe.py`。
4. 合併：`python scripts/videos/render.py --dry-run` 看每天的章節，沒問題就去掉 `--dry-run`；完成後跑 `python scripts/videos/verify_render.py`。章節標籤改了要重做時加 `--dates <日期> --redo`（分段檔沿用，幾秒就好）。
5. 準備上傳：
   1. `python scripts/videos/upload_prepare.py --excerpt-input`，把 `excerpt-input.json` 交給 AI，指示用 `scripts/videos/excerpt-prompt.md`；
   2. `python scripts/videos/upload_prepare.py --add-excerpts <AI 的輸出>`：只收逐行和日誌一致的原文；
   3. `python scripts/videos/upload_prepare.py` 產生 `manifest.json`、每天的 `.txt`、`playlists.json` 和 `CODEX_TASK.md`。說明欄要先給使用者看過再上傳。
      - 說明欄最後一行是 hashtag：每個動作各一個中文和英文（對照表在 `scripts/videos/hashtags.json`，新動作要補上），再加 `#重訓`。使用者想點 hashtag 參考別人的影片。
      - 每支都會設定錄製日期（訓練日）、類別「運動」，並加入播放清單：全部訓練、每個月，以及錄過 3 天以上的動作各一個、教練課。影片一律公開（2026-11-27 起），播放清單一律不公開。
6. 上傳（交給 Codex，模型一律 **gpt-6.1-terra**；`~/.codex/config.toml` 的預設是別的模型，所以 `-m` 一定要寫）：
   - 先在同一則訊息裡把說明欄給使用者看，並提醒上傳期間不要碰滑鼠鍵盤、不要按 Esc（每支約 10 分鐘），使用者同意後再開始。
   - 先開 Studio 分頁：`Start-Process chrome https://studio.youtube.com`（不要讓 Codex 開空白分頁或 watch 頁，會中斷）。
   - 用 Step 0 給的 codex.exe 完整路徑（不要寫死 hash 資料夾），在 `_render/upload/` 背景執行：
   ```bash
   "<codex.exe>" exec -m gpt-6.1-terra -c 'model_reasoning_effort="xhigh"' -c 'service_tier="fast"' --skip-git-repo-check - < CODEX_TASK.md
   ```
   - 結束後**看 `results.json`**，不要看結束碼：失敗（例如 401 `token_revoked`，要請使用者 `codex login`）時結束碼也可能是 0。
   Codex 依 `results.json` 續傳，已傳的會跳過。上傳時會同時設定播放清單、錄製日期和類別。
   - **已上傳的影片要改附加資料時**（例如 hashtag 表改了、某個動作滿 3 天而有了新的播放清單）：先跑 `upload_prepare.py`，再跑 `python scripts/videos/metadata_prepare.py`。它會列出附加資料和 `metadata-results.json` 紀錄不同的影片，寫進 `metadata.json`；接著讓 Codex 照 `CODEX_METADATA_TASK.md` 在 Studio 逐支修改，這一輪不用上傳檔案：
     ```bash
     "<codex.exe>" exec -m gpt-6.1-terra -c 'model_reasoning_effort="xhigh"' -c 'service_tier="fast"' --skip-git-repo-check - < CODEX_METADATA_TASK.md
     ```
   - 工具順序（使用者 2026-11-25 指定，寫在兩份 `CODEX_*TASK.md` 裡）：Codex **優先用 Chrome 工具**（ChatGPT Chrome 擴充功能的瀏覽器工具）；不能用時先用 computer use 在 Chrome 打開 ChatGPT 擴充功能、再重試 Chrome 工具；真的不行才退回 computer use 直接操作 Chrome 視窗（截圖、點擊、輸入，選檔時在 Windows「開啟」對話框輸入完整路徑）。從 Codex 26.1027 起，命令列啟動時 Chrome 工具都會回報「The browser access host is unavailable」：Chrome 工具要有桌面 app 傳給工作的存取通道（`BROWSER_USE_ACCESS_PIPE_PATH`、`BROWSER_USE_ACCESS_VERIFYING_IDENTITY`），`codex exec` 拿不到這兩個變數，而且這是權限檢查，不要繞過。這是已知問題（openai/codex#59334 等，2026-11-25 還沒修）。2026-11-25 用 CLI 0.167.0／app 26.1117 再試，打開 ChatGPT 側邊欄後也一樣失敗，所以實際上還是靠 computer use 上傳。要用 Chrome 工具只能在 Codex 桌面 app 裡開工作，貼上任務說明。用 computer use 時會佔用滑鼠和鍵盤。Claude in Chrome 一次只能交給網頁 10 MB 的檔案，沒辦法上傳這些影片。
7. 檢查能不能播（版權）：
   ```bash
   PYTHONIOENCODING=utf-8 python scripts/videos/check_playback.py <這次上傳的日期…>
   ```
   健身房的背景音樂常被 Content ID 認領（2026-11-26 查過：116 支裡 14 支有聲明，都不是版權警告）。使用者不開營利，**只要能播就好，被消音也可以**，所以：
   - 能播、能嵌入、台灣看得到 → 沒事。只在少數國家看不到（常見是 RU、BY）也不用處理，回報一句就好。
   - 不能播、不能嵌入、或台灣看不到 → 告訴使用者是哪一支、哪首歌；處理方式是在 Studio 版權聲明頁「採取行動 → 清除歌曲」（只消音那段），**要使用者同意才做**。
   - 腳本看不出只拿營利、不封鎖的聲明（對使用者沒影響）。要看是哪首歌：程式內建瀏覽器窗格已登入使用者的 YouTube（不要登出、不要改其他設定），Studio 先切到「Marco's workout」頻道（`UCYpNHz3J74z4LiJUQQ-uE2Q`；預設開的是個人頻道），開 `https://studio.youtube.com/video/<影片 ID>/claims`，或看「內容」清單的「限制」欄。
   - 不要一次查上百支：連續抓觀看頁約 100 次後 YouTube 會暫時回 HTTP 429。
8. 產生影片清單並驗證：
   ```bash
   python scripts/videos/build_videos_json.py
   pnpm validate:data
   ```
   驗證會檢查：每一段都對得到當天那個動作的訓練紀錄、組號不超過組數、時間不重疊。每支影片也要有 `canvas`（畫面尺寸，取自 `_render/<日期>.json`），網站的播放器用它決定直式或橫式。
9. 照 Step 4、Step 5 commit（含 `data/videos.json`）並部署。

### 注意
- 瀏覽權限：**影片一律公開、播放清單一律不公開**（使用者 2026-11-27 決定：Gemini 讀不到不公開的影片；當天把之前的影片全部改成公開，之後上傳也預設公開）。`upload_prepare.py` 寫死影片 `public`、播放清單 `unlisted`，`CODEX_TASK.md` 也照這樣寫。播放清單要不要公開，等使用者決定，**不要自己改**。補附加資料的那一輪（`CODEX_METADATA_TASK.md`）不會動影片的瀏覽權限。公開之後 YouTube 搜尋、推薦和 Google 影片搜尋都找得到，說明欄的日誌原文也會被搜到（使用者知道）。改既有影片的瀏覽權限用 Studio「內容」清單的批次編輯（全選 → 編輯 → 瀏覽權限），不用一支一支開。
- 直式而且 3 分鐘以內的影片會被 YouTube 當成 Shorts，手機上不顯示章節、也不能跳到指定時間；`render.py` 會把這種日子改成橫式輸出。
- 用未經 Google 稽核的 API 上傳，影片會被永久鎖成「私人」，所以上傳要透過 YouTube Studio 網頁。
- YouTube 只靠說明欄的時間戳記產生章節（第一個從 0:00 開始、每段至少 10 秒）。「Marco's workout」頻道已在 2026-10-29 啟用進階功能，章節會在影片處理完後出現，每日上傳上限也已提高。
- `results.json` 可能帶 UTF-8 BOM（PowerShell 寫的）；腳本都用 `utf-8-sig` 讀。

## 首次使用（init-baseline）

如果 `.sync_hashes.json` 不存在：

```bash
python3 <trainlog>/scripts/sync_journals.py \
  --entries-dir "<Apple日誌條目>/Entries" \
  --data-dir "<trainlog>/data" \
  --init-baseline
```

## 差異比對機制

腳本用 HTML `<body>` 內容的 MD5 hash 做差異偵測（忽略 `<head>` 和 CSS，
因為 Apple 每次匯出時 style 定義可能變動，但 body 內容不變）。

- **新條目** → 自動新增
- **舊條目 HTML 沒變** → 跳過
- **舊條目 HTML 有變** → 存入 `.pending_updates.json`，由使用者確認

## 解析器修正後重建（--reparse）

日常同步只會解析「新的」或「HTML 有變」的條目。若修正了解析器，舊條目不會自動重新解析，要跑：

```bash
python3 <trainlog>/scripts/sync_journals.py --entries-dir "<Apple日誌條目>/Entries" --data-dir "<trainlog>/data" --reparse
```

它會用目前的 HTML 重建所有原文並更新 hash，最後列出「內容有變動」的日期（只差空白的不算）。
接著對這些日期比對新舊原文，把先前漏掉的動作或組數補進 `training_data.json`（Step 2 的規則）。

## 注意事項

- `sync_journals.py` 只用 Python 標準庫
- 空行與段落一律依「有沒有文字」判斷，不能看 `p1`／`p2`／`p3` 這類 class：Apple 每篇匯出的 class 名稱不固定（2026-10-22 曾因此把整篇內容當空行丟掉）
- 清單（`<ol>`／`<ul>` 的 `<li>`）會轉成 `1. `／`- ` 開頭的行
- HTML 解析只抽取文字，多媒體會被忽略
- `.gitignore` 已排除 `.pending_updates.json`
