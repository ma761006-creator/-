# 給 Claude 的工作規則

本倉庫的共同規則寫在 [README.md](README.md) 的「共同規則」一節，所有專案都適用；修改前先讀。重點：

- 每個專案一個資料夾（`sodium-api/`、`pdf-to-markdown/`、`line-assistant/`），根目錄只放共用設定，不放專案程式。
- 改動只動相關專案的資料夾；若需動到根目錄共用檔案（`pytest.ini`、`requirements-dev.txt`、`.gitignore`），要確認不影響其他專案。
- 新增專案時照 README 的「新增專案步驟」補齊 `pytest.ini`、`requirements-dev.txt` 與專案表格。
- 提交前在根目錄跑 `python -m pytest`。
- `sodium-api` 的臨床邏輯有 Python（`main.py`）與 JS（`static/sodium-engine.js`）兩份，改一邊要同步另一邊。
- `pdf-to-markdown` 的轉換規則也有 Python（`pdf2md/converter.py`）與 JS（`pdf2md/web/pdf2md-core.js`）兩份，同上。
