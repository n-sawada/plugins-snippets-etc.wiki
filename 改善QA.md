* Subversion管理下でのコードレビュ  
・codebragツール  

* 実装系
  * UIAlertControllerダイアログ押下するまで後続処理を止める方法  
→returnで返す、呼び元でBool値判定でまたreturnすればよい

* ドキュメント系
  * [Markdownでドキュメントを作成する](http://androidnote.logdown.com/posts/156948-markdown)  
・pandoc（markdown以外に,pdf,html,docx,epub等無数のフォーマットに対応し、相互に変換できる）  
・wkhtmltopdf（pdf,psフォーマ）ットへ変換するコンバータ。pandocでは、pdfへの変換は外部のコンポーネントを追加しなければならないが、その代用としてwkhtmltopdfを使用する。  


* テスト
  * XCTest、対象メソッド内で分岐網羅を確認する方法（NSErrorを返す、別のクラスのメソッドを使用しているなど）