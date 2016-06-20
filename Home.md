## やること  

### Gitlab構築  
 * 何のため？  
・ソースレビュ効率向上  
・並行開発のためのバージョン管理  
・コミットーメール連携  
https://blog.apar.jp/linux/3555/#GitLab-2  

### Redmine構築
・課題管理
・Mantisとの違い、何が嬉しいか


計画できることはWBSで。計画できないことはチケットで
WBSとBTSを併用することが大事
WBS側には「QA対応工数」とか「バグ対応工数」みたいな枠を積んでおくと良いでしょう。あとはチケットの枚数や工数を積み上げて伸長率を見ていれば予定と実績の差を把握することができます。

チケットはコミュニケーション手段
上記のようなQAやバグにチケットを使うようになるとメールが圧倒的に減ります。


8. Redmine導入に失敗するパターンは決まっている

Redmineを導入して失敗しているケースは以下のようなものがあげられます。
 はじめから完全な入力を求めルールを重視しすぎる、メンバーがついてこない”自己満足リーダーケース”
 最低限の規律をつくらずに、プロジェクトごと放置される”結局みんなメモ帳でタスク管理に戻るのねケース”
 高性能のツールさえ使えばうまくいくと考えて導入しはじめた”夢と希望にあふれるだけのケース”
 ssssssssssss「うちは独自だから」といって個別に立てたのに使わない”私はあなたと違うのよケース”


160620

・テストプロジェクトのsheme設定を変更したい  
　Xcodeでチーム開発するとき、ビルド Scheme を共有する方法  
　http://qiita.com/hterada/items/3006a2b6fb57d8cd6c11  

ただし、Source Controlに出ないのでターミナルでadd xxxしてファイル追加する  
http://amattn.com/p/better_apps_clang_weverything_or_wall_is_a_lie.html  
http://stackoverflow.com/questions/35233564/how-to-find-unused-code-in-xcode-7  

http://natsuapps.com/note/2013/05/warning-types.html  

⌘+8（吹き出し）で一連のビルドログ見られる  

Objective-C のコードレビューチェックリスト  
http://qiita.com/uasi/items/61dc9df0013c5c65822e  
