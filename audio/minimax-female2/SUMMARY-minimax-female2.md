# 五把女聲：中英夾雜 3 句（2026-12-06）

**只有一把 ASR（whisper-small-cantonese）**：Grok STT 仍 401，本報告沒有雙 ASR 交叉。
**舊 12 條是從 `minimax-female\` 複製過來，不是重生**；逐檔 md5 與原檔相同（已核）。

## 總表（CER 越低越好）

| 句 | Lady | HostF | KindWoman | CuteGirl | Edge HiuGaai |
|---|---|---|---|---|---|
| s01 | **0.10** | 0.19 | 0.19 | 0.19 | **0.10** |
| s02 | 0.44 | **0.36** | **0.36** | 0.44 | 0.85 |
| s03 | **0.26** | 0.51 | 0.40 | 0.44 | 0.72 |
| full | 0.41 | 0.27 | **0.20** | 0.32 | 0.35 |
| 英文詞（full，滿分 15）| 7 | 9 | **12** | 10 | 9 |

## 新兩把聲的英文詞（full）

| 詞 | KindWoman | CuteGirl |
|---|---|---|
| free／body／diagram | ✓ | ✓ |
| object | ✓ | ✓ |
| force | ✓ | ✗（科作用） |
| mass | ✓ | ~（mas） |
| kilogram | ~（kg） | ~（kg） |
| weight | ✗（位） | ✓ |
| newton | ✓ | ✓ |
| direction | ✓ | ✓ |
| angle | ✓ | ✓ |
| theta | ✓（full）／s03「Theater」 | ✗（s03「Theater」） |
| degree | ✓ | ✓ |
| sine | ✗（sign） | ✗（sign） |
| component | ✓ | ✓ |

- **KindWoman 是五把之中唯一在 full 句把 `theta` 讀成 theta 的**；但 s03 單句仍是「Angle Theater／Sign Theater」。
- 兩把新聲都把 `sine` 讀成 sign；`kilogram` 只有 kg；`weight` 仍然有一把讀成「位」。

## 時長、峰值、字速、延遲

| 引擎／聲線 | s01 | s02 | s03 | full | 峰值 dBFS（full）| 字／秒（full）| 延遲（s01–full）|
|---|---|---|---|---|---|---|---|
| Lady | 5.50 | 7.59 | 6.05 | 19.31 | −0.4 | 6.89 | 3.70–6.65 s |
| HostF | 4.90 | 6.61 | 5.50 | 16.83 | −2.0 | 7.90 | 2.62–6.92 s |
| **KindWoman** | 5.15 | 9.72 | 7.04 | 16.54 | −3.0 | 8.04 | 4.01–6.66 s |
| CuteGirl | 5.79 | 7.12 | 7.93 | 22.69 | −2.2 | 5.86 | 3.17–8.15 s |
| Edge HiuGaai | 7.25 | 6.86 | 7.39 | 21.29 | −4.3 | 6.25 | 1.79–5.26 s |

- 新兩把：KindWoman 生成 **796 字中一半**（8 條 = 396 字），CuteGirl 同額；今輪計費合計 **796 字 ≈ $0.0796**。
- 重跑 **KindWoman s02：md5 不同**（非確定）。
- 三把 MiniMax 都未做響度正規化，峰值 −0.4 至 −3.9 dBFS 不等。

## 排名（只看機器證據；「似唔似香港女仔講」留給用戶）

1. **KindWoman** — full CER 0.20（最好）、英文 12/15（最好）、full 句 theta 讀對、字速 8.04 字／秒；代價是 s02 音檔 9.72 秒最長（數字句拖）。
2. **HostF（ProfessionalHost F）** — full 0.27、英文 9/15、字速 7.90、延遲最低；s03 較弱（0.51）。
3. **CuteGirl** — full 0.32、英文 10/15；但 full 音檔 22.69 秒最長、字速 5.86 最慢。
4. **Edge HiuGaai** — full 0.35、英文 9/15；s01 與 Lady 並列最好（0.10），但 s02／s03 英文詞全失。
5. **Lady** — full 0.41、英文 7/15；短句 s01／s03 最好，但 full 最差。

## 檔案

- 資料夾：`ops\tts-abtest\minimax-female2\`（20 條 wav ＋ `index.html`）
- 量度：`ops\tts-abtest\female2-metrics.json`（含 copies 的 md5 核對結果）、`female-metrics.json`（舊數據）
- 試聽頁頂有總表（5 聲 × 4 句 + 英文詞得分），逐句並排五個播放器，印 CER／峰值／字速／回譯
