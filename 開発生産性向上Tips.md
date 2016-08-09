### ランチャー「Alfred2」

| コマンド | 説明 |
| ---- | ---- |
| alt + Space | Alfred Hotkey |
| rs | System > Restart |
| lo | System > Log Out |
| sd | System > Shut Down |
| def | Dictionary |
| ss | スクリーンセーバー起動 |
| trash | ゴミ箱表示 |
| et | ゴミ箱空にする |
| quitall | 全てのアプリケーションを終了する |
| eject | メディアの取り出し |
| ejectall | 全てのエディアの取り出し |




・Default Results > Extras > All  
・File Search > Don't Show > Emails, Bookmarks, Contacts, Histroy, Calendar  

### クリップボード拡張「Clipy」

| コマンド | 説明 |
| ---- | ---- |
| ⌥⌘v | 履歴メニュー |
| Shift + ⌘ + v | メインメニュー |

### Mac Shortcut

| コマンド | 説明 |
| ---- | ---- |
| Alt + tab | 同一アプリケーションのウィンドウ切替え |

### Browser Shortcut（firefox）

| コマンド | 説明 |
| ---- | ---- |
| ⌘ + k | カーソルを検索バーに移動 |
| ⌘ + l | カーソルをアドレスバーに移動 |

### 仮想デスクトップ固定化

TODO: 

### リモートデスクトップ

TODO: 

### Xcode Shortcut

| コマンド | 説明 |
| ---- | ---- |
| **ファイル操作** | __ |
| ⌘ + shit + o | ファイル検索 |
| ⌘ + ctrl + ↑/↓ | .m/.h切替 |
| ⌘ + ctrl + ←/→ | 履歴移動 |
| ⌘ + 0 | 左サイドメニュ開閉 |
| ⌘ + alt + 0 | 右サイドメニュ開閉 |
| ⌘ + 1~8 | 左サイドメニュタブ切替 |
| ⌘ + f | ファイル内検索 |
| ⌘ + alt + f | ファイル内置換 |
| ⌘ + shift + j | 今開いているファイルのリストのカーソル移動 |
| ⌘ + shift + f | プロジェクト内ファイル検索 |
| ⌘ + ⌥ + j | ファイル一覧フィルター |
| ⌘ + shift + y | デバッグエリア開閉 |
| ctrl + 1 | (project navigatorで)呼び出し元検索 |
| **実行** | __ |
| ⌘ + r | 実行 |
| ⌘ + b | ビルド |
| ⌘ + . | 中止 |
| ⌘ + shift + k | クリーン |
| ⌘ + i | ビルド後instruments起動 |
| ⌘ + shift + b | 静的解析 |

### ローカルキャッシュ

TODO:

### cURLコマンド

TODO:

### 自動化検討チェックリスト

自動化検討の処理が、

1. 自動化した時に長い目で見て時間の節約になるか。
2. 複雑な手順でミスしやすいか。
3. 単純作業か。
4. ミスした時にどの程度リスクがあるか。

やるなら、時間割決める（１時間目：情報収集、２時間目：継続／検証、etc.）  

### ドキュメント

**クラス/UML図**  

コードができるまで：ホワイトボード＋デジカメ（図を**丁寧に**描くための努力は極力ゼロにする）  
コードができた後：コードから図を自動生成  

* TODO:(Mac El Capitanでは、Doxygen+Graphvizで作成できるはずだが出力されない）  
* Pluginあり（KSHObjcUML）  
* [appledocでドキュメント生成](http://qiita.com/mtgto/items/c97c59d93fe67d748055)

**ER図**  

TODO:  

### テスト駆動設計

**循環的複雑度（Cyclomatic Complexity）**  
TODO:  

* [Objective-C のコードの循環的複雑度を測るツール](http://saturday-dory-fever.blogspot.jp/2012/05/objective-c.html)

**コードカバレッジ**  

TODO:

**XCTest（機能、性能、UI）**  

TODO:

**正規表現**  

TODO:頻出、使いどころ  

**マクロ（シェル）**

TODO:  
** テスト自動化 **
* テストケース作成  
　・入力が一つで、出力が複数（html, excel, pdf)あるものが望ましい。（webであったような）  
　・  
* フレームワーク
　・Testing With Frankk  
　・