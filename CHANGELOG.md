# 変更履歴

**利用者から見える変更だけ**を書く。内部の作り直しは「何が良くなったか」に翻訳して書き、
経緯そのものは [`docs/redesign-plan.md`](docs/redesign-plan.md) の実施記録に置く。

バージョンの正は [`src/manifest.json`](src/manifest.json) の `version`。
[`README.md`](README.md) の「バージョンと変更履歴」の節と**対で**更新する（過去に片方だけ古くなった。監査 #44）。

1.10.0 以前は git のコミット履歴を参照（このファイルは 2.0.0 から始めた）。

**英語の併記**: 英語対応のリリースから、各バージョンに日本語の項目のあとへ `### English` の節を足し、
同じ内容を英語で書く（ファイルは分けない。片方だけ古くなるのを防ぐため）。
用語は popup の英語表示（`src/_locales/en/messages.json`）に揃える。それより前のバージョンは訳さない。

*From the release that adds English, each version has an `### English` section with the same changes in English.
Earlier versions are in Japanese only.*

---

## 3.2.0 — 2026-12-24

### 加わったこと

- **フィルターのせいで表示が0件のとき、その場に「すべてのフィルターを解除」ボタンを出すようにしました。**
  押すと役割・種別のフィルターがすべてONになり、発言者での絞り込みも外れます。検索キーワードはそのまま残ります

### 変わったこと

- **件数のボタン（「配信者: 3」など）で、複数を選んで絞り込めるようになりました。**
  これまでは押すたびにその1つだけの表示に切り替わっていました。すべて表示しているときに押すとその1つだけになり、
  続けてほかのボタンを押すと追加されます。もう一度押すと外れ、最後の1つを外すとすべての表示に戻ります

### English

- **When filters hide every comment, a "Clear all filters" button now appears right there.**
  It turns every role / type filter on and clears the person filter. Your search keyword is kept
- **The count buttons ("Streamer: 3" and so on) can now be combined.** Previously each click switched to
  that one alone. When everything is shown, clicking a button shows only that one; clicking others adds them.
  Click again to remove one, and removing the last one brings everything back

## 3.1.1 — 2026-11-30

### 直ったこと

- **DOMモードで、メンバーシップギフトの購入（「〜のメンバーシップ ギフトを 10 個贈りました」）が
  取り込まれていなかったのを直しました。** YouTube がチャット欄でこの告知の作りを変えたため、
  「加入・ギフト」に1件も入らなくなっていました
- **YouTube のチャットから発言者で絞り込んだとき、役割・種別のフィルターで隠れていた
  その人のコメントも表示するようにしました。** これまでは、たとえば「モデレーター」だけを ON にした状態で
  メンバーを Alt+クリックすると、その人のコメントがすべて隠れて一覧が空になっていました。
  絞り込みを解除すると、フィルターの設定どおりの表示に戻ります

### English

- **In DOM mode, gifted membership purchases ("Sent 10 … gift memberships") are picked up again.**
  YouTube changed how this announcement is built in the chat, so nothing was showing up under "Joins & gifts"
- **When you filter to one person from the YouTube chat, all of their comments are now shown, even those
  hidden by the role / type filters.** Previously, with only "Moderator" turned on, Alt+clicking a member
  hid every one of their comments and left the list empty. Clearing the person filter brings the filters back

## 3.1.0 — 2026-10-03

### できるようになったこと

- **ポップアップの設定（歯車）から表示言語を切り替えられるようになりました。**
  「表示言語」で 自動（ブラウザ）/ English / 日本語 を選ぶと、ポップアップがその言語で開き直ります。
  設定画面の「言語」と同じ設定なので、どちらで変えてももう一方にも反映されます
- **ポップアップの設定から設定画面を開けるようになりました。**
  設定の下にある「詳しい設定」ボタンを押すと、設定画面が開きます

### English

- **You can now switch the display language from the popup settings (gear icon).**
  Choose Auto (browser) / English / 日本語 under "Language" and the popup reopens in that language.
  It is the same setting as "Language" on the settings page, so changing either one updates the other
- **You can now open the settings page from the popup settings.**
  Click the "All settings" button at the bottom of the settings panel

## 3.0.1 — 2026-10-02

### 直ったこと

- **DOMモードで、YouTube のチャット欄を「上位のチャット ↔ チャット」と切り替えても、
  コメントが二重に並ばなくなりました。** これまでは切り替えた時点でチャット欄に出ていた
  コメントがもう一度取り込まれ、同じ行が2回並んで件数も増えていました。
  同じ人が同じ分に同じ文を本当に2回送った場合は、これまでどおり2件として並びます

### English

- **In DOM mode, switching YouTube's chat between "Top chat" and "Live chat" no longer duplicates comments.**
  Previously, the comments shown in the chat at the moment of switching were picked up again, so the same
  rows appeared twice and the counts went up. If someone really sends the same message twice in the same
  minute, it still appears as two comments

## 3.0.0 — 2026-10-01

### できるようになったこと

- **英語で使えるようになりました。** ポップアップと設定画面が日本語と英語に対応しました。
  ふだんはブラウザの言語に従い（日本語のブラウザではこれまでどおり日本語）、
  設定画面の「言語」で English / 日本語 を選ぶこともできます。
  拡張機能の名前とツールバーのツールチップは、Chrome の仕様でブラウザの言語のままです

### English

- **The extension is now available in English.** The popup and the settings page support English and Japanese.
  They follow your browser language by default, and you can also choose English or 日本語 under
  "Language" on the settings page. The extension name and the toolbar tooltip always follow the browser
  language (a Chrome limitation)

## 2.2.1 — 2026-09-18

### 直ったこと

- **配信者・モデレーターの発言もスーパーチャットも無い配信で、メンバー・一般のコメントが
  ポップアップを開いたあとの分しか出なかったのを直しました。**
  保存はされていたのに読み出していなかったため、閉じて開き直すたびに消えたように
  見えていました。いまは開いたときに保存済みのぶんもすべて表示します

## 2.2.0 — 2026-09-18

### できるようになったこと

- **YouTubeのチャット側から、発言者で絞り込めるようになりました。**
  チャットの名前かアイコンを **Alt+クリック** すると、その人で絞り込んだ状態で
  ポップアップが開きます（素のクリックは YouTube の「ブロック」「報告」のメニューのままです）。
  ポップアップが自動で開かない環境でも、次に手で開いたときに絞り込みが効きます

## 2.1.3 — 2026-09-17

### 直ったこと

- **2.1.2 でもまだアイコンが頭文字（@）のままの行が多かったのを直しました。**
  アイコン画像がチャットに出るタイミングは YouTube 次第で、少し待つだけでは
  半分ほど間に合っていませんでした。コメントは待たずにすぐ表示し、
  アイコンは用意でき次第あとから差し替えます（すでに表示している行にも入ります）

## 2.1.2 — 2026-09-17

### 直ったこと

- **コメント一覧のアイコンが頭文字（@）のままになることが多かったのを直しました。**
  DOMモードでは、チャットに行が出た直後はまだアイコン画像が用意されておらず、
  ほとんどの行でアイコンを取り損ねていました。画像が出そろうのを少しだけ待ってから
  取り込みます（待ちきれなかった行もコメントそのものは落としません）
- **スーパーチャットの行に、投げたステッカーがアイコンとして出ることがあったのを直しました。**

## 2.1.1 — 2026-09-17

### 直ったこと

- **絵文字が名前の文字のままになることがあったのを直しました。**
  2.1.0 で画像になるのは `:_hearts:` のようにコロンで囲まれた名前の絵文字だけで、
  `2BROOtojya` のようにコロンの無い名前の絵文字（多くのチャンネルのメンバー限定絵文字と、
  YouTube 標準の絵文字の一部）は名前の文字のまま出ていました。
  名前の形によらず画像で表示します

## 2.1.0 — 2026-09-17

### 増えたこと

- **メンバー限定絵文字が画像で表示されるようになりました。**
  これまでは `:_hearts:` のような短縮名の文字のまま出ていました。
  `:yt:` のような YouTube 標準の絵文字も同じく画像になります。
  画像が読み込めなかったときは、これまでどおり短縮名の文字を出します
  （APIモードは画像URLが取れないため、従来どおり短縮名のままです）

## 2.0.1 — 2026-09-08

### 直ったこと

- **インストール直後に「API key not found」のエラーが出なくなりました。**
  既定の DOMモードは APIキーを使いませんが、YouTube のページを開いた拡張機能が
  APIモード用の問い合わせを毎回していたため、拡張機能の一覧にエラーとして残っていました。
  DOMモードでは問い合わせ自体をしません（動作には影響していませんでした）

## 2.0.0 — 2026-09-08

10回のセッション（フェーズ0〜9）に分けて `src/` 全体を作り直した。
機能の追加は少ないが、**取り込み・保存・描画・ライフサイクルの仕組みが全部変わっている**ため
メジャーバージョンとした。46件の欠陥と6つの構造的な原因を片付けている
（[`docs/audit-2026-09.md`](docs/audit-2026-09.md) / [`docs/redesign-plan.md`](docs/redesign-plan.md)）。

### 要求する権限が減りました

- `activeTab` と `tabs`（**全タブのURLとタイトルを読む権限**）を**削除**。
  YouTube のタブのURLはホスト権限だけで読めるため、そもそも要らなかった
- ホスト権限を `*://*.youtube.com/*` → `https://*.youtube.com/*` に狭め（平文HTTPを外した）、
  `*://*.googleapis.com/*` → `https://www.googleapis.com/youtube/v3/*` に**APIのパスまで限定**
- 増えたのは `alarms`（1分ごとの見張り。**権限の警告は出ない種類**）だけ

権限は実質減る方向なので、更新時に拡張機能が無効化されることはありません。

### 直ったこと・良くなったこと

- **フィルターが過去のコメントにも効く。** 取り込みは全件になり、フィルターは表示側だけの操作に
  なった。あとからトグルをONにすれば、それまで隠れていたコメントも遡って出てくる
  （これまでは取り込み時にフィルターをかけていたため、OFFにしていた分は永久に失われていた）
- **数千件たまってもポップアップが固まらない。** 一覧は新着分だけを足す描画に変わり、
  検索の初回で全件を作り直すこともなくなった
- **Service Worker が終了してもコメントの取得が続く。** 状態の持ち方を1つに畳み、
  1分ごとの見張り（`chrome.alarms`）が止まった監視を拾い直す。
  **APIの割り当て（quota）エラーで止まったあとも、放置すれば自動で再開する**
- **YouTube の「上位のチャット ↔ チャット」を切り替えても止まらない。**
  チャット欄の中身が差し替わったことを検知して監視を張り直す
- **チャットを読み取れているかがトップバーに出る。** 読めていれば緑の点。
  「動いているのにコメントが増えない」のか「そもそも読めていない」のかが分かる
- **Tab キーだけでフィルターとダークモードを操作できる。** フォーカスの枠も見えるようにした。
  **設定画面もダークテーマに追従する**（これまではポップアップだけだった）
- **履歴の保存先が IndexedDB になった。** 書き込み量が桁で減り、
  コメントが増えるほど重くなる・容量を使い切って監視が止まる、が起きにくくなった。
  **これまでの履歴（直近5配信ぶん）は初回起動時に自動で引き継がれる**
- ポップアウトしたチャット窓で、スクリプトが二重に動くことがあったのを修正
- 動画を切り替えた直後に「自動停止しました」と出ることがあったのを修正

### 内部（利用者からは見えない）

- コメントの型・ID・検索用文字列を `src/shared/comment.js` に一本化（3つの実行環境から読む）
- 履歴の保存を `src/shared/store.js`（IndexedDB）に一本化。テーマの適用は `src/shared/theme.js`
- ポップアップと Service Worker の通信を `chrome.runtime.connect` のポートに変更
- ESLint と GitHub Actions の CI を導入。テストは 281 件（`npm test` / `npm run lint`）
- ビルド手順は無いまま。`src/` をそのまま読み込める性質は維持している

---

## 1.12.5 — 2026-09-06

- チャットからコピーした語に混ざる不可視文字（ゼロ幅スペースなど）で検索が0件になるのを修正

## 1.12.4 — 2026-09-06

- 検索が全角・半角の違いや末尾のスペースで取りこぼすのを修正

## 1.12.3 — 2026-09-05

- 全件スキャンでもスーパーステッカーの画像が揃うまで待つように修正

## 1.12.2 — 2026-09-05

- 新着のスーパーステッカーで画像とステッカー名が落ちるのを修正

## 1.12.1 — 2026-09-05

- 一般バッジのコントラストと、フィルターのON/OFF表示を改善

## 1.12.0 — 2026-09-05

- スーパーステッカーの画像そのものをポップアップに表示（DOMモードのみ）

## 1.11.0 — 2026-09-05

- スーパーチャット／スーパーステッカーと、メンバーシップ（新規加入・継続・ギフト購入）に対応。
  フィルターのトグルが4つから6つになった
