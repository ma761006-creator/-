# 專案總覽

這個倉庫的 `main` 分支是主資料夾：每個專案各有一個子資料夾，根目錄只放所有專案共用的規則與設定。

| 資料夾 | 專案 | 說明 |
| --- | --- | --- |
| [`sodium-api/`](sodium-api/README.md) | 血鈉鑑別診斷與臨床計算 API | FastAPI 後端＋單頁網頁介面（瀏覽器端運算，與 API 對拍） |
| [`pdf-to-markdown/`](pdf-to-markdown/README.md) | PDF 轉 Markdown 工具（`pdf2md`） | 命令列／Python 函式庫＋不上傳檔案的網頁版 |
| [`line-assistant/`](line-assistant/README.md) | LINE 私人小助手 | 透過 LINE 與 Claude 對話，含提醒、筆記、網路搜尋 |

## 共同規則

所有專案都遵守以下規則；新增專案時也照做。

### 資料夾結構

```
<專案資料夾>/
├── README.md          # 專案說明：用途、安裝、啟動、測試
├── requirements.txt   # 只列這個專案自己的套件
├── tests/             # 這個專案的測試
└── ...                # 程式碼
```

- 一個專案一個資料夾，資料夾名稱用小寫英文加連字號（例：`sodium-api`）。
- 專案的程式、測試、說明都放在自己的資料夾裡，**不要放在根目錄**，也不要跨資料夾引用其他專案的程式。
- 專案內的路徑一律相對於專案資料夾（指令都在專案資料夾內執行）。
- 測試檔名在整個倉庫內不可重複（例：`test_<專案>.py`），因為所有專案的測試會一起執行。

### 根目錄共用檔案

| 檔案 | 用途 |
| --- | --- |
| `README.md` | 本檔：專案索引與共同規則 |
| `CLAUDE.md` | 給 Claude 的工作規則（指向本檔） |
| `.gitignore` | 所有專案共用的忽略規則 |
| `pytest.ini` | 共用測試設定；`pythonpath` 與 `testpaths` 列出每個專案 |
| `requirements-dev.txt` | 一次裝齊所有專案的套件與測試工具 |

### 新增專案步驟

1. 建立 `<專案資料夾>/`，放入 `README.md`、`requirements.txt`、`tests/`。
2. 在 `pytest.ini` 的 `pythonpath` 與 `testpaths` 加上該專案。
3. 在 `requirements-dev.txt` 加一行 `-r <專案資料夾>/requirements.txt`。
4. 在本檔的專案表格加一列。

### 分支與提交

- `main` 是主分支，存放所有專案的最新穩定版本。
- 開發新功能時從 `main` 開分支，完成後以 Pull Request 合併回 `main`；一個 PR 只改一個專案為原則。
- 提交前在根目錄執行全部測試，確認沒有破壞其他專案。
- 機密（API key、token、`.env`）與本機資料庫（`*.db`）不得提交。

## 安裝與測試（全部專案）

```bash
pip install -r requirements-dev.txt
```

```bash
python -m pytest
```

網頁版對拍測試需要 node；沒有 node 或未執行 `npm install --prefix pdf-to-markdown/pdf2md/web` 時，那幾個測試會自動跳過。

各專案的啟動方式見各自的 README。

> ⚠️ 醫療相關專案僅作為臨床決策輔助與教學用途，輸出內容不構成醫療處方。
