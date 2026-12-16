# IR_GenAI Project

## Set Up
1. Install dependencies with `pip install -r requirements.txt`.
2. Copy the relevant `.env.example` to `.env` and fill your private values as described below. Each Proj_* / env1 / env2 directory may target a different database.
3. Start `app.py` from the same working directory used for the original application.

## Website Introduction
- **index.html**: Serves as the homepage.
- **about.html**: Provides an introduction to this project and its contributors.
- **crawl.html**: Helps you fetch the necessary data. (Please retrieve data daily.)
- **emotion.html**: Dynamic update sentiment score & Let you get sentiment visualization(dynamic).
- (Notice:短周期得出結果為主，分批顯示可視圖，因為這受限於database的api request量，建議1個月最佳，極限是2年左右，如果有錯誤，可能導致server中斷，再請重開server)
- **Data.html**: Search article by source、date、sentiment.
- (Notice:建議盡量不要都不選，會需要跑很久的時間，因為資料集很大，網路負荷不了)

## About Database
- 請參考word中的資料庫介紹
- 請在此資料夾查看"CSV資料庫"以csv存各個資料表，並分別存DB1和DB2的資料庫內容。
- 請在此資料夾查看"sql資料庫"以sql存各個資料表，並分別存DB1和DB2的資料庫內容。

## About Original Program(about sentiment and crawler)
- crawl請參考"news(原始爬全部的爬蟲)"
- 產生sentiment score請參考"sentiment"

## Other File
- Word:Report(TermProject I_word)
- PDF:Report(TermProject I_pdf)
- PDF:TermProject Team4_ppt(pdf)

## Questions?
If you have any questions, please contact one of the contributors.

## 私密設定與 API Key

先在供應商管理頁撤銷曾經公開的憑證；刪除程式碼或 Git 歷史不會撤銷憑證。只使用你有權限且仍在使用的專案，已停權或不再使用的 Google 專案不要建立替代 key。

1. 複製 `.env.example` 為 `.env`，用本機編輯器填入自己的值；不要把真實值寫進程式碼、README、前端 bundle 或截圖。
2. `.env` 不會自動被所有程式載入。已有 `load_dotenv()` 的 Python 入口會依原設定讀取；其他入口先將變數載入目前 shell，再啟動程式。
3. Bash（在專案根目錄）：`set -a; . ./.env; set +a`。PowerShell 可用 `$env:VARIABLE_NAME = Read-Host "Private value"` 在目前工作階段設定；請勿在指令歷史直接貼入金鑰。不要輸出或記錄環境變數的值。
4. 每個子專案有自己的 `.env.example` 時，在相同資料夾複製為 `.env`；保持原先執行目錄。Production 使用部署平台的 private environment/secret 設定。

- Gemini：登入 [Google AI Studio API keys](https://aistudio.google.com/apikey)，在自己的可用、已授權專案檢視／管理 key，填入 `GEMINI_API_KEY`；`GOOGLE_API_KEY` 為相容別名。不要為已退休或停權專案建立新 key。取得方式見 [官方文件](https://ai.google.dev/gemini-api/docs/api-key)。
- News API：登入 [News API](https://newsapi.org/) 帳號的 key 頁面，填入 `NEWS_API_KEY`。見 [官方認證文件](https://newsapi.org/docs/authentication)。
- Supabase：在自己的專案 Dashboard → Settings → API keys / Connect 取得 `SUPABASE_URL` 與適合後端的 `SUPABASE_KEY`。secret / service_role 能繞過 RLS，只能保存在後端，不能傳給瀏覽器；前端使用 publishable/anon key 並正確設定 RLS。見 [官方 key 指南](https://supabase.com/docs/guides/api/api-keys)。

### 提交前檢查

安裝 pre-commit 後執行 `pre-commit install`。本專案使用 Gitleaks v8.30.1，輸出全部遮蔽，不驗證金鑰有效性。完整歷史可執行 `gitleaks git --redact=100 --log-opts="--all --full-history -m" .`；目前檔案可執行 `gitleaks dir --redact=100 .`。GitHub Actions 使用相同固定版本及 checksum。公開 Firebase client config 的規則例外僅限該類 config 路徑與 current_key 欄位，不能當成 restrictions 已檢查或憑證已撤銷的證明。
