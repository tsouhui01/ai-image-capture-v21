# AI 智慧畫面辨識逐題截圖系統 V2.1－雲端共享／在地儲存版

## 特色

- 雲端開啟
- 本機運算
- 本機儲存
- 不經過 Google Drive
- 不需上傳影片
- 適合老師、學生、研習營共同使用

## 適合部署方式

最推薦使用 GitHub Pages。

## 檔案

只需要一個檔案：

```text
index.html
```

## GitHub Pages 部署步驟

1. 建立 GitHub 帳號。
2. 建立新 Repository，例如：
   ```text
   ai-image-capture-v21
   ```
3. 上傳 `index.html`。
4. 進入 Repository 的 Settings。
5. 左側選 Pages。
6. Source 選：
   ```text
   Deploy from a branch
   ```
7. Branch 選：
   ```text
   main / root
   ```
8. 儲存後等待 1～3 分鐘。
9. GitHub 會提供網址，例如：
   ```text
   https://你的帳號.github.io/ai-image-capture-v21/
   ```

## 使用方式

1. 使用最新版 Google Chrome 或 Microsoft Edge 開啟網址。
2. 按「選擇儲存資料夾」。
3. 建議選擇 Windows 桌面。
4. 系統會建立：
   ```text
   桌面\Image Capture\
   ```
5. 選擇 MP4 影片。
6. 按「開始智慧辨識」。

## 輸出結果

```text
Image Capture
├─ Q001.jpg
├─ Q002.jpg
├─ Q003.jpg
└─ 分析紀錄.csv
```

## 推薦設定

| 設定 | 建議值 |
|---|---:|
| 每隔幾秒取樣 | 0.8 |
| 穩定畫面門檻 | 4.5 |
| 新題目差異門檻 | 11 |
| 最短換題間隔 | 2.5 |
| 連續穩定次數 | 2 |
| 圖片品質 | 90% |
| 最大寬度 | 1280 |

## 調整建議

截圖太多：

```text
新題目差異門檻提高到 14～18
最短換題間隔提高到 4～6
```

漏題：

```text
每隔幾秒取樣改成 0.5
新題目差異門檻降低到 7～9
最短換題間隔調成 1.5～2
```

## 注意

此版本使用瀏覽器 File System Access API。
若無法選擇資料夾，請改用最新版 Chrome / Edge。
若仍受限，請改用 V2.2 Windows 本機版。
