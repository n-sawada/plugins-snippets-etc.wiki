* Subversion管理下でのコードレビュ  
・codebragツール  

* 実装系
  * UIAlertControllerダイアログ押下するまで後続処理を止める方法  
→returnで返す、呼び元でBool値判定でまたreturnすればよい

* テスト
  * XCTest、対象メソッド内で分岐網羅を確認する方法（NSErrorを返す、別のクラスのメソッドを使用しているなど）