# Link Creator

把任何網址加到手機主畫面，點開就直接前往**你指定的那一頁**。

👉 **線上使用：https://ccwang116.github.io/link-creator/**

## 為什麼需要這個工具

手機瀏覽器都有「加入主畫面」功能，但很多網站加入後，**點開只會回到首頁，而不是你當時所在的頁面**。

例如你想把某個網站的「訂單查詢」頁加到主畫面，結果每次點開都是那個網站的首頁，還要自己再點進去。

### 原因

這些網站通常做成了 PWA（Progressive Web App），網站裡有一份 `manifest.json`，其中的 `start_url` 指定了「從主畫面打開時要進入哪一頁」：

```json
{
  "start_url": "/"
}
```

只要網站有這份設定，手機在「加入主畫面」時就會**忽略你目前所在的網址**，改存 `start_url`。大部分網站都把它設成首頁。Android Chrome 一定會照這個設定，較新版本的 iOS Safari 也會。

這是網站本身的設定，一般使用者沒辦法更改。

### 這個工具怎麼解決

Link Creator 本身**刻意不放 manifest**，所以「加入主畫面」時，手機會照常存下目前的網址。這個工具會把你指定的外部網址放進捷徑的網址裡，從主畫面打開時再自動跳過去：

```
主畫面捷徑
  → https://ccwang116.github.io/link-creator/go.html?u=<你指定的網址>
  → 自動跳轉到你指定的網址
```

這樣不管對方網站的 `start_url` 設成什麼，都會直接打開你要的那一頁。

## 使用方式

1. 用手機瀏覽器打開 [Link Creator](https://ccwang116.github.io/link-creator/)
2. 貼上想加到主畫面的網址，可以另外取一個名稱
3. 按「產生捷徑」
4. 依畫面上的步驟加入主畫面：
   - **iOS Safari**：分享 → 加入主畫面
   - **Android Chrome**：右上角 ⋮ → 加到主畫面

主畫面上的圖示會用名稱的第一個字自動產生。

## 隱私

- 沒有後端、沒有資料庫，也不需要登入。
- 你輸入的網址只會存在**你自己的主畫面捷徑**裡，不會上傳到任何伺服器。
- 但網址會出現在捷徑連結的參數裡，所以如果網址本身含有登入 token 等敏感資訊，建議不要使用。

## 已知限制

- 從主畫面點開時，會先短暫經過 Link Creator 的頁面，才跳到目標網址。
- 在「加入主畫面」之前請不要重新整理頁面，否則會直接跳到目標網址。
- Android Chrome 不一定會採用自動產生的圖示，有時會顯示瀏覽器預設的圖示。
- 只支援 `http://` 和 `https://` 網址。

## 技術說明

純 HTML + JavaScript，沒有使用任何框架，也不需要建置。

| 檔案 | 用途 |
|---|---|
| `index.html` | 輸入網址、產生圖示，用 `history.replaceState` 把網址列換成 `go.html?u=...`，再顯示加入主畫面的步驟 |
| `go.html` | 從主畫面打開時載入這頁，驗證網址後用 `location.replace()` 跳轉 |

### 本機開發

```bash
python3 -m http.server 8000
```

打開 http://localhost:8000。要用手機測試的話，手機連同一個 Wi-Fi，打開 `http://<電腦 IP>:8000`。

### 部署

使用 GitHub Pages：Settings → Pages → Source 選 **Deploy from a branch**，分支選 `main`，資料夾選 `/ (root)`。
