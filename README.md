# 桌遊典藏室

把自製網頁桌遊擺進 3D 胡桃木書櫃：抽盒、打燈、開盒，然後在新分頁開始玩。

## 檔案

```
index.html            整個網站（設定區在最上方）
covers/avalon.jpg     阿瓦隆封面
covers/timebomb.jpg   驚爆倫敦封面
桌遊匯入範本.json      批次新增用的範本
firestore.rules       Firebase 規則（含阿瓦隆、最後一線、櫃子）
```

## 一、放上 GitHub Pages

1. 建一個新的 repo，把上面的檔案整包上傳（`covers` 資料夾要保留）。
2. 到 Settings → Pages，Source 選 `Deploy from a branch`，Branch 選 `main`，按 Save。
3. 約一分鐘後打開 `https://你的帳號.github.io/repo名稱/`。

直接在電腦上點兩下 `index.html` 也能開，但瀏覽器不允許讀取旁邊的封面圖，會先顯示自動產生的封面。放上網路後就正常。

## 二、開啟跨裝置同步與密碼

可以沿用阿瓦隆那個 Firebase 專案，不用另外開。

**1. 貼上設定**
Firebase 主控台 → 專案設定 → 你的應用程式，複製 `firebaseConfig`，貼進 `index.html` 最上方設定區的 `firebase`。這組資料公開沒關係，真正的保護在第 3 步。

**2. 設定密碼**
- Authentication → Sign-in method → 啟用「電子郵件／密碼」。
- Authentication → Users → 新增使用者：信箱填 `keeper@example.com`（和設定區的 `adminEmail` 相同，不需要是真的信箱），密碼填你想要的，建議 12 個字以上。

**3. 更新 Firestore 規則**
把 `firestore.rules` 的內容整份貼到 Firestore Database → 規則，按「發布」。這份是以 TimeBomb_cardless 現有的規則為底，阿瓦隆和最後一線的規則原封不動，只在最後加了櫃子的部分。

如果你在主控台另外改過規則，就只複製最後「桌遊典藏室」那一段，貼進原本的規則裡。

**4. 第一次使用**
打開網站，點右上角的鎖頭輸入密碼，到「匯入與同步」按「把目前的桌遊上傳到雲端」。之後在任何裝置新增，其他裝置會馬上看到。

要換密碼：在 Authentication → Users 刪掉這個使用者，用同一個信箱和新密碼重建。

## 三、新增桌遊

**用網頁**：解鎖後點「新增桌遊」。只有名稱必填。

**用 JSON**：點「匯入與同步」→「匯入 JSON」，或把檔案拖進網頁。同名的桌遊會更新，不會重複。

| 欄位 | 說明 |
|---|---|
| `name` | 名稱，必填 |
| `nameEn` | 英文名稱 |
| `url` | 遊戲網址 |
| `cover` | 封面圖網址，或 repo 裡的路徑，例如 `covers/xxx.jpg`；留空會自動畫一張 |
| `color` | 書背顏色，例如 `#173d2e` |
| `players` | 人數，例如 `"3-6"` |
| `time` | 分鐘數 |
| `type` | 陣營推理、策略、合作、派對、家庭、卡牌 |
| `icon` | 書背與盒內徽章：`chalice` `bomb` `crown` `star` `compass` `tower` `leaf` `hourglass` |

## 四、盒子大小怎麼決定

1. 時間越長、人數越多，盒子越大；卡牌和派對遊戲小一級，策略和合作大一級。
2. 名稱會換算成固定數字，決定同級裡的版型和 ±4% 的差異，所以每台裝置看到的都一樣。
3. 有封面圖時，正面比例跟著圖片走。

想調整，改 `index.html` 裡的 `FORMATS`（三種尺寸）和 `boxSize`（分級規則）。
