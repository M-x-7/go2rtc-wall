# go2rtc-wall

4×4 監控牆，**單一 HTML 檔、零依賴、零建置**。

**線上預覽：<https://m-x-7.github.io/go2rtc-wall/>**　先看一下這是什麼。
這個頁面只是前端，沒有內建任何影像，所以沒接 go2rtc 時只會看到空白的連線提示；
要看到畫面，請自備 go2rtc 並依下面的步驟設定，或下載 `index.html` 在本機使用。

這個倉庫只有前端。**影像來源要自己準備 go2rtc** —— 這裡不含、也不會幫你安裝
[go2rtc](https://github.com/AlexxIT/go2rtc)，不含任何攝影機位址或帳號密碼。

介面是參考 **VAST2** 這套監控管理軟體的頁面做的：藍色頂端狀態欄、每格上緣的深灰
名稱列與紅底「直播」標記、格子之間無間隔。純粹是外觀上的參考，沒有使用它的任何
程式碼或素材，與 VAST2 及其開發商沒有任何關係。

```
瀏覽器 ──► index.html ──► 你的 go2rtc ──► RTSP 攝影機
          （這個倉庫）    （你自己架）
```

連線位址與攝影機清單存在瀏覽器的 `localStorage`，所以同一份檔案可以給不同人、
連不同主機，不需要改程式碼。

---

## 一、先把 go2rtc 架起來（必要）

go2rtc 是一個單執行檔的 RTSP 轉 WebRTC/MSE/HLS 閘道，不需要安裝。

1. 到 [AlexxIT/go2rtc releases](https://github.com/AlexxIT/go2rtc/releases) 下載
   對應平台的執行檔
2. 把這個倉庫的 `go2rtc.example.yaml` 複製成 `go2rtc.yaml`，填入自己的 RTSP 網址
3. 啟動：

```bash
./go2rtc -config go2rtc.yaml
```

4. 開 `http://127.0.0.1:1984` 確認每一路都有畫面

`go2rtc.example.yaml` 裡面有各廠牌的 RTSP 路徑範例、特殊字元的 URL 編碼、
多來源備援、以及 `#timeout` / `#keyframe` 這些參數的說明。

**`go2rtc.yaml` 會含帳號密碼，已經寫進 `.gitignore`，不要推上任何公開倉庫。**

## 二、開啟前端

下載 `index.html`，直接用瀏覽器開就能用，**不必跟 go2rtc 放在一起**，go2rtc 在哪台
機器都可以。預設指向 `http://127.0.0.1:1984`，go2rtc 在別台就按上方的「連線設定」
改位址。清單是空的時會自動去問 go2rtc 有哪些串流，所以通常不用另外設定。

這種開法對 go2rtc 來說是跨來源，建議讓 go2rtc 放行，見下面「go2rtc 需要的設定」；
不放行也能播，只是會退回較耗資源的 iframe 模式。

---

## 匯出 / 匯入設定

設定視窗左下角有「匯出設定」「匯入設定」。整份設定存成一個 `.json`：

```json
{
  "app": "go2rtc-wall", "version": 1,
  "base": "http://127.0.0.1:1984",
  "mode": "webrtc", "fit": "contain", "stagger": "800",
  "cams": [
    { "src": "cam01", "name": "一樓大門", "on": true }
  ]
}
```

`mode` 是傳輸方式，`fit` 是縮放，`stagger` 是每格依序啟動連線的間隔（毫秒），
這三項都是上方狀態欄的設定。

- 匯出的是**視窗裡現在這份**，所以剛打完還沒按儲存的名稱也會一起出去
- 匯入是**合併**：`src` 已經在清單裡的就套用名稱，不在的就新增到最後。
  所以「清除設定」之後重新自動搜尋，再匯入舊檔，名稱就全部回來了
- 匯入後要按「儲存」才生效，按「取消」等於沒發生過
- 也吃簡化格式：`[{"src":"cam01","name":"一樓大門"}]` 或 `["cam01","cam02"]`
- 清單裡有 `rtsp://帳號:密碼@…` 時，匯出會先跳確認，**因為 .json 會包含密碼**

## 直接貼 RTSP 網址（免改 go2rtc.yaml）

攝影機清單的每一路可以填 go2rtc 的串流名稱，**也可以直接貼完整的 RTSP 網址**。

go2rtc 的 `api/ws?src=<網址>` 收到不是既有串流名稱的 `src` 時，會即時建立一路
同名串流（`streams.GetOrPatch`），所以不必事先寫進 `go2rtc.yaml`。

沒自訂名稱時，標籤只會顯示 `主機:埠 / 路徑尾段`，不會把帳號密碼印在畫面上。

**注意事項：**

- 帳號密碼會存進這台瀏覽器的 `localStorage`
- 這條路徑等於開放 go2rtc 連到任意 RTSP 來源，所以 API 不要暴露到公網
- `exec:`、`echo:` 這類來源會被 go2rtc 的 `Validate` 擋掉，含空白的來源也會被拒
- 這種串流不會寫進 `go2rtc.yaml`，重啟後消失（但頁面下次播放時會重新建立）
- 常態使用還是建議寫進 `go2rtc.yaml`：可以掛主＋子碼流多來源、密碼不會散在瀏覽器裡

---

## go2rtc 需要的設定

頁面不是由 go2rtc 自己提供時（本機直接開檔案、GitHub Pages 都算），建議讓 go2rtc 放行跨來源請求：

```yaml
api:
  origin: "*"
```

沒設的話頁面會自動退回 iframe 模式（仍可播放，但較耗資源），
而「讀取串流清單」會失效，只能手動輸入名稱。

**但 `origin: "*"` 等於允許任何網站**對你的 `localhost:1984` 發請求、列出串流、
拉影像——只要你用那台電腦瀏覽到惡意網頁。請只在內網、風險可接受的環境使用。

想完全不開這個洞，就讓頁面由 go2rtc 自己提供（同源，不需要 `origin`）：

1. 取得 [go2rtc 的 `www` 資料夾](https://github.com/AlexxIT/go2rtc/tree/master/www)
   （倉庫按 **Code → Download ZIP**，解壓後取出），放到 `go2rtc.yaml` 旁邊。
   下載 releases 的執行檔看不到這個資料夾，因為網頁是編譯進執行檔的
2. 把這個倉庫的 `index.html` 複製進去，改名成 `wall.html`
3. `go2rtc.yaml` 加上：

```yaml
api:
  static_dir: "www"
```

4. 重啟 go2rtc，用 `http://127.0.0.1:1984/wall.html` 開啟，位址欄留空即可（會自動用當前網址）

`static_dir` 會**完全取代**內建網頁、沒有 fallback，所以要整個 `www`：本頁的播放器
（`video-stream.js`）就在裡面，只放一個 `index.html` 會抓不到它。改名成 `wall.html`
是為了不蓋掉 `www` 裡原本的 `index.html`，這樣 go2rtc 的管理介面還在。

## HTTPS / GitHub Pages 的限制（重要）

GitHub Pages 一律是 https，而 go2rtc 預設是 http，所以會踩到兩層限制：

**第一層：混合內容。** https 頁面載入 http 資源會被擋，只有本機位址例外。

**第二層：Local Network Access（Chrome 142 起）。** 從公網來源（github.io）連
本機或區網位址需要使用者授權，Chrome 會跳權限詢問，按允許。
`loopback-network`（127.0.0.1）和 `local-network`（10./172.16-31./192.168.）
是兩個獨立權限；企業環境可用 `LocalNetworkAccessAllowedForUrls` 政策預先放行。

這代表 `fetch()` 必須宣告目標位址空間，否則在 DNS 解析前就被擋掉。本頁的
`discover()` 已經會自動判斷並帶上 `targetAddressSpace`（`loopback` 或 `local`），
認不出來的主機名稱一律不標——標錯而實際解析到公網位址，瀏覽器會直接 abort。

| go2rtc 位址 | 從 GitHub Pages (https) |
|---|---|
| `http://127.0.0.1:1984` | Chrome/Edge 需授權；Safari 不行 |
| `http://192.168.x.x:1984` | 從別台機器開 → 擋掉 |
| `https://你的網域:1985` | 可以 |

**最重要的一點：GitHub Pages 版只有在「開頁面的那台電腦就是跑 go2rtc 的那台」
時才有意義。** 從別台機器開，`127.0.0.1` 指的是那台自己，而填區網 IP 又會被擋。
要多台機器看同一個 go2rtc，就得讓 go2rtc 走 HTTPS（`api.tls_listen` + 憑證）。

## 授權

MIT
