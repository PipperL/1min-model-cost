# 1min.ai 模型點數追蹤

> **非官方資料 / Unofficial data**
> 本 repo 是個人整理的 1min.ai 模型點數紀錄，與 1min.ai 及其營運公司無關，也未經其背書。
> 點數為使用者在 App 中看到的「點數估算」（one page）數值，不是官方公開定價；資料可能延遲、錯誤或隨時變動，請以 1min.ai 官方畫面為準。
> This repository is a personal record of model credit estimates shown in the 1min.ai app. It is not affiliated with or endorsed by 1min.ai. The figures may be delayed, inaccurate, or out of date; always refer to the official app.

1min.ai 各模型的點數（輸入 / 輸出）、上下文長度、知識截止日與預定停用日，約每月更新一次，並記錄每次的變化。

**線上檢視**：<https://pipperl.github.io/1min-model-cost/>（可搜尋、排序，點選模型看點數歷史曲線）

## 檔案

| 檔案 | 說明 |
|---|---|
| `index.html` | 網頁檢視（GitHub Pages）：可搜尋、排序的模型表、點數歷史曲線、最近事件；預設只看聊天模型，可切換顯示全部 |
| `MODELS.md` | 最新的聊天模型點數表（Markdown，可直接貼到筆記） |
| `CHANGELOG.md` | 變更紀錄，新的在最上面；沒有變化的月份不寫 |
| `data/latest.json` | 最新一份（含日期與筆數），給程式讀 |
| `data/models.csv` | 最新一份，每個模型一列（含非聊天功能的模型） |
| `data/history.csv` | 歷史：每次更新 × 每個模型一列，可直接 pivot 或畫折線圖 |
| `data/events.csv` | 變更事件，每個事件一列 |
| `data/snapshots/YYYY-MM-DD.json` | 每次更新的完整快照（其他檔案都由它產生） |
| `last_checked.json` | 最後一次檢查的時間，以及是否有變化 |

## 欄位

| 欄位 | 說明 |
|---|---|
| `model_id` | 模型 ID（Claude 去掉 `us.anthropic.` 前綴與 `-v1`、`-v1:0` 後綴） |
| `catalog_id` | 原始的模型 ID |
| `name`、`provider` | 顯示名稱、供應商 |
| `status` | `ACTIVE` 或 `DISABLED` |
| `unified_chat` | 是否為聊天模型（`true` / `false`） |
| `input_credits`、`output_credits` | 輸入、輸出點數（one page 估算值） |
| `context_words` | 上下文長度（字數）；沒有則為空 |
| `cutoff_date` | 知識截止日（來源的原始文字，格式不一，可能是 `Jan 2026`、`Unknown`） |
| `released_at`、`deprecation_date` | 發布日、預定停用日（`YYYY-MM-DD`）；沒有則為空 |
| `output_input_ratio` | 輸出點數 ÷ 輸入點數（只在 CSV） |

## 事件（`events.csv`）

欄位：`date, model_id, event, field, old, new, pct`。

| `event` | 說明 |
|---|---|
| `added`、`removed` | 新增、移除（不在收錄清單） |
| `credits_changed` | 輸入或輸出點數改變，`pct` 為變動百分比 |
| `status_changed` | `status` 改變 |
| `chat_flag_changed` | `unified_chat` 改變 |
| `deprecation_changed` | 預定停用日出現、改變或消失 |
| `context_changed`、`cutoff_changed` | 上下文長度、知識截止日改變 |
| `name_changed` | 名稱或供應商改變（`field` 指出是哪一個） |

## 讀取範例

`PipperL` 換成這個 repo 的擁有者。CSV 為 UTF-8（無 BOM）；Excel 若亂碼，請用「資料 → 從文字 / CSV」匯入並選 UTF-8。

```python
import pandas as pd
base = "https://raw.githubusercontent.com/PipperL/1min-model-cost/main/data"
history = pd.read_csv(f"{base}/history.csv")
history.pivot(index="date", columns="model_id", values="input_credits")
```

```sql
-- DuckDB
SELECT * FROM read_csv_auto('https://raw.githubusercontent.com/PipperL/1min-model-cost/main/data/events.csv')
WHERE event = 'credits_changed' ORDER BY date DESC;
```
