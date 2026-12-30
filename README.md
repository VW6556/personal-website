# personal-website

個人網站與 Linux 環境排查技術筆記，以純靜態 HTML 呈現，透過 GitHub Pages 發布。

🌐 線上瀏覽：<https://vw6556.github.io/personal-website/>

## 收錄文章

| 頁面 | 主題 | 內容重點 |
| --- | --- | --- |
| [`linux-audio-sdw-fix.html`](linux-audio-sdw-fix.html) | Linux 音效無聲：SoundWire ACPI Machine Driver 排查與修復 | Ubuntu 24.04 下 PipeWire 只顯示 Dummy Output、`sof_sdw` 機器驅動未載入；從核心 ACPI 機器匹配表定位根因，修補並重新編譯核心模組（Intel ARL-S 筆電／Kernel 6.17） |
| [`vscode-ime-fix.html`](vscode-ime-fix.html) | VS Code 在 Linux 無法輸入中文的排查與修復 | Ubuntu 24.04＋VS Code Snap 無法以 IBus Chewing 切換中文輸入；從 Snap 隔離問題定位根因並整理修復步驟 |

## 網站結構

- `index.html`：首頁與文章導覽。
- `linux-audio-sdw-fix.html`、`vscode-ime-fix.html`：獨立單檔文章，樣式與內容皆內嵌，無外部資源相依。
- `LICENSE`：MIT License。

## 本機預覽

直接用瀏覽器開啟 `index.html`，或在此目錄啟動簡單靜態伺服器：

```bash
python3 -m http.server 8000
```

然後開啟 `http://localhost:8000/`。

## 授權

本專案採用 MIT License，詳見 [`LICENSE`](LICENSE)。

