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

| 檔案         | 用途                                                                                               |
| ------------ | -------------------------------------------------------------------------------------------------- |
| `index.html` | 輸入網址、產生圖示，用 `history.replaceState` 把網址列換成 `go.html?u=...`，再顯示加入主畫面的步驟 |
| `go.html`    | 從主畫面打開時載入這頁，驗證網址後用 `location.replace()` 跳轉                                     |

### 本機開發

```bash
python3 -m http.server 8000
```

### 部署

使用 GitHub Pages

---

## English

Add any URL to your phone's home screen, and open **the exact page you chose** with one tap.

👉 **Try it: https://ccwang116.github.io/link-creator/**

### Why this tool exists

Mobile browsers let you "Add to Home Screen", but on many websites the shortcut **opens the homepage instead of the page you were on**.

Say you want a shortcut to a site's "Order Status" page. Every time you tap it, you land on the site's homepage and have to navigate there again.

#### The cause

These sites are usually built as PWAs (Progressive Web Apps). They include a `manifest.json` whose `start_url` decides which page opens when launched from the home screen:

```json
{
  "start_url": "/"
}
```

When a site has this setting, the phone **ignores your current URL** and saves `start_url` instead, which most sites set to the homepage. Android Chrome always follows it, and newer versions of iOS Safari do too.

This is configured by the website itself, and regular users can't change it.

#### How Link Creator solves it

Link Creator **deliberately has no manifest**, so "Add to Home Screen" saves the current URL as usual. The tool puts your target URL into the shortcut's own URL, and redirects to it when you open the shortcut:

```
Home screen shortcut
  → https://ccwang116.github.io/link-creator/go.html?u=<your URL>
  → redirects to your URL
```

So no matter what the target site's `start_url` is, the shortcut opens the page you want.

### How to use

1. Open [Link Creator](https://ccwang116.github.io/link-creator/) in your phone's browser
2. Paste the URL you want on your home screen, and optionally give it a name
3. Tap 「產生捷徑」 (Create shortcut)
4. Follow the on-screen steps to add it to your home screen:
   - **iOS Safari**: Share → Add to Home Screen
   - **Android Chrome**: ⋮ menu (top right) → Add to Home screen

The home screen icon is generated automatically from the first character of the name.

### Privacy

- No backend, no database, no sign-in.
- The URL you enter is stored **only in your own home screen shortcut** and is never uploaded to any server.
- However, the URL does appear as a parameter in the shortcut link, so avoid using it for URLs that contain sensitive data such as login tokens.

### Known limitations

- When opened from the home screen, the shortcut briefly passes through a Link Creator page before redirecting.
- Don't refresh the page before adding it to your home screen, or it will redirect straight to the target URL.
- Android Chrome may not use the generated icon and may show the browser's default icon instead.
- Only `http://` and `https://` URLs are supported.

### Technical notes

Plain HTML + JavaScript. No framework, no build step.

| File         | Purpose                                                                                                                                       |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `index.html` | Takes the URL, generates the icon, uses `history.replaceState` to change the address bar to `go.html?u=...`, then shows the Add to Home Screen steps |
| `go.html`    | Loaded when the shortcut is opened; validates the URL and redirects with `location.replace()`                                                 |

#### Local development

```bash
python3 -m http.server 8000
```

#### Deployment

Deployed with GitHub Pages.
