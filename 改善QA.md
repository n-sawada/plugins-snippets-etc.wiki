* Subversion管理下でのコードレビュ  
・codebragツール  

* 実装系
  * UIAlertControllerダイアログ押下するまで後続処理を止める方法  
→returnで返す、呼び元でBool値判定でまたreturnすればよい

* ドキュメント系
  * [Markdownでドキュメントを作成する](http://androidnote.logdown.com/posts/156948-markdown)  
・pandoc（markdown以外に,pdf,html,docx,epub等無数のフォーマットに対応し、相互に変換できる）  
・wkhtmltopdf（pdf,psフォーマ）ットへ変換するコンバータ。pandocでは、pdfへの変換は外部のコンポーネントを追加しなければならないが、その代用としてwkhtmltopdfを使用する。  

  * メンテコストが最小でかつ実装に必要十分な設計書の記載レベルとは？  
　・http://sugamasao.hatenablog.com/entry/20060814/1155583787  
　・http://local.joelonsoftware.com/mediawiki/index.php/Project_Aardvark_Functional_Specification_%28Jp%29  
　・[EXCEL設計書 Vol.1 怪文書大公開](http://rocky-manobi.com/blog/?tag=%E8%A8%AD%E8%A8%88%E6%9B%B8)  
　・[詳しすぎる詳細設計書](http://d.hatena.ne.jp/SiroKuro/20100106/1262784265)

* テスト
  * XCTest、対象メソッド内で分岐網羅を確認する方法（NSErrorを返す、別のクラスのメソッドを使用しているなど）