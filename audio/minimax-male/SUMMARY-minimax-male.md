# 男聲 podcast 候選（MiniMax）— 2026-12-06

**只有一把 ASR（whisper-small-cantonese）**：Grok STT 仍 401。

## A. 聲線清單查核（`POST /v1/get_voice`, `voice_type: system`）

清單共 **332 把**，每筆只有 `voice_id`、`voice_name`、`description`、`created_time`，**冇語言欄位**，所以粵語支援只能靠 ID 前綴／描述／實測判定。

### 明確標粵語（6 把，4 女 2 男）

| voice_id | 性別 | 描述 |
|---|---|---|
| `Cantonese_ProfessionalHost（F)` | 女 | 中性專業女主持 |
| `Cantonese_GentleLady` | 女 | 平靜溫柔 |
| `Cantonese_CuteGirl` | 女 | 柔和可愛 |
| `Cantonese_KindWoman` | 女 | 友善親切 |
| **`Cantonese_ProfessionalHost（M)`** | **男** | **中性專業男主持（podcast 款）** |
| **`Cantonese_PlayfulMan`** | **男** | **有感情、俏皮的男聲** |

**漏網一個**：`Cantonese_podacast_host_1`（上一輪用過的 podcast 男聲）**唔在 `/get_voice` 清單內**，但用 ID 直接生成仍然成功——即係清單本身唔完整，唔可以只信清單。

### 普通話系聲線（32 把）——上次完全未查

`/get_voice` 只標「Standard Mandarin」或地區口音，**冇一把寫支援 Yue**。今次抽 3 把男聲實測（`language_boost=Chinese,Yue`）：

- `Chinese (Mandarin)_Radio_Host`（電台主持）
- `Chinese (Mandarin)_Male_Announcer`（男播音員）
- `Chinese (Mandarin)_Southern_Young_Man`（南方口音青年）

實測結果：三把都出到音，whisper 回譯係**粵語字面**（保留「嘅／係／咗」，冇普通話的／是／了），CER 同粵語聲線同級（0.29–0.35 full）。**但 ASR 唔可以證明佢真正用粵語音系**——要人耳確認。判定方式：清單冇標 Yue，靠「實測 + ASR 無普通話標記」列為候選，不當已證實。

## B. 五把男聲實測（同一批三句＋full）

| 聲線 | s01 | s02 | s03 | full | 英文詞(full) | F0 中位 | 時長(full) | 峰值(full) |
|---|---|---|---|---|---|---|---|---|
| ProfessionalHost(M) | 0.19 | 0.41 | 0.40 | 0.30 | 10/15 | 123.7 Hz | 17.31 s | **−0.0 dB** |
| **PlayfulMan** | 0.19 | 0.36 | 0.40 | **0.22** | **12/15** | 113.2 Hz | 17.74 s | −2.5 dB |
| Mandarin Radio Host | 0.19 | 0.56 | 0.49 | 0.29 | 11/15 | 129.9 Hz | 18.25 s | −3.3 dB |
| Mandarin Male Announcer | 0.19 | 0.39 | 0.40 | 0.35 | 8/15 | 108.8 Hz | 18.89 s | −3.5 dB |
| Mandarin Southern Young Man | 0.19 | 0.33 | 0.49 | 0.33 | 9/15 | 104.6 Hz | 16.32 s | −8.1 dB |

字速（full）：HostM 7.68、Playful 7.50、RadioHost 7.29、Announcer 7.04、Southern 8.15 字／秒。

### 關鍵英文字逐個（full 句）

| 聲線 | theta | sine | kilogram | newton | weight |
|---|---|---|---|---|---|
| HostM | Theater | sign | kg | Newton | 位 |
| **PlayfulMan** | **theta（唯一讀對）** | sign | kg | Newton | weight |
| RadioHost | Theater | Sign | kg | Newton | weight |
| Announcer | Theater | sign | kg | Newton | 位 |
| Southern | Theater | sign | kg | Newton | 位 |

（`kilogram` 五把全部只讀 kg；`sine` 五把全部讀 sign。）

## C. 年輕化小掃描（PlayfulMan）

| 檔 | pitch | F0 中位 | p10–p90 | 時長 | CER |
|---|---|---|---|---|---|
| Playful-base-s02 | 0 | 100.1 | — | 7.2 s | 0.333 |
| Playful-base-full | 0 | 102.3 | — | 17.7 s | 0.274 |
| Playful-p2-s02 | +2 | 114.7 | — | 6.6 s | 0.410 |
| Playful-p4-s02 | +4 | 126.6 | — | 7.1 s | 0.359 |

- pitch +2：+14.6 Hz（**+2.4 半音**）；pitch +4：+26.5 Hz（**+4.1 半音**）。
- 男聲拉高 4 半音仍然穩定，未見明顯「唱歌」或失真（機器層面：CER 0.359 vs 基準 0.333，屬單次噪聲範圍）。
- 但單次 CER 不可信（見下），要判斷「有冇失真」仍要人耳。

## D. 成本與延遲

- B 段 5 把 × 4 句：**1,990 計費字 ≈ $0.199**；C 段 4 條：388 字 ≈ $0.0388。合計 **$0.238**。
- 每次呼叫延遲約 2.6–8.2 s（長句較久）。
- 重跑 HostM s02：md5 不同（非確定）。

## E. 推薦

**`Cantonese_PlayfulMan` 最值得試**（男聲 podcast + 中英夾雜）：
- full CER **0.22** 最低、英文詞 **12/15** 最高；
- **唯一一把在 full 句把 `theta` 讀成 theta** 的男聲；
- 峰值 −2.5 dBFS（安全），字速 7.50；
- 年輕化：`pitch +2` 得 +2.4 半音、`pitch +4` 得 +4.1 半音，都穩定。

次選 `Cantonese_ProfessionalHost（M)`（full 0.30、英文 10/15，但 full 峰值 **−0.0 dBFS** 已貼近削波，要用要先壓低）。

普通話系三把：實測出到粵語字面，但**語言未證實**，而且 `theta` 全部讀 Theater、`sine` 全部 sign，唔見得比 PlayfulMan 好；只有 RadioHost 的聲底接近電台主持，可作備選但要人耳先確認係唔係真粵語。

**提醒**：單次 CER 不可信——同設定重跑可差 0.105，跨時段同一設定可差 0.475。以上排名只作參考，最終要你耳聽，最好每把聽 s01（純中文）＋ full（中英夾雜）各一次。

## F. 檔案

- `ops\tts-abtest\minimax-male\`：5 把 × 4 句（20 檔）＋ 2 個 s02 參照（複製，md5 已核）＋ 4 條年輕化 ＋ `voices.json`（332 把原始清單）＋ `index.html`
- 量度：`male-metrics.json`、`male-young.json`
