# Flutter

### 概要
Google製のマルチプラットフォームの開発フレームワーク

Android / iOS / Web / Windows / macOS / Linux の６つのプラットフォームに一度に対応できるという凄いもの

他にマルチプラットフォームとしてReactNativeやMicrosoftが提供しているXamarinなどがある。


※ もっと詳しくはこちらを参照

https://zenn.dev/kazutxt/books/flutter_practice_introduction/viewer/03_chapter1_introduction

---

### 開発言語
言語はDart（ダート）を使用

主にFlutterでのアプリ開発に使用する言語でこれ一つ覚えれば
AndroidとiOS開発が可能なので個人的には美味しいと感る。

JavaScriptが持つ問題点を改善したもののようで主に以下の特徴がある。

* オブジェクト指向型
* 動的型付けと静的型付けの使用が可能
* JavaScriptやJavaに似ている
* 操作性がシンプルで使用しやすい
* セキュリティ性能にも優れている
* 大規模なアプリ開発に向いている

比較的に新しい言語でYoutube講座に使われている関数が既に非推薦なっていたりする。（RaisedButtonみたいな）
 
※ もっと詳しくはこちらを参照

https://hnavi.co.jp/knowledge/blog/dart/#title1
 
---

### 開発環境設定

**Flutterの環境構築(Mac編)**

https://zenn.dev/kboy/books/ca6a9c93fd23f3/viewer/5232dc

**Flutterの環境構築(Windows編)**

https://zenn.dev/kazutxt/books/flutter_practice_introduction/viewer/06_chapter1_environment
 
### 開発環境構築の感想

エミュレーターで成果物を確認するため、Android Studioと最新のXcode(version 15)が必要になるが、

自分みたいに古いMacbookだとインストールできない。（泣）

仕方なくWindowsで構築したが、Android Studioの場合、intel CPUはHAXMが必須であるがインストールエラーになる。

原因としてはWindowsの仮想化技術を無効にする必要があってBIOS設定が必要だが、

自分の場合、MacbookのBootcampでwindowsを利用しているのでBIOS接近ができない。。。

結局、実機でのテストのみになった。（泣）
 
コードエディターはVSCodeが利用可能で設定がほとんど要らなかったのが嬉しいかった。流石神アプリ
 
### 他参考サイト

Flutterの公式ドキュメント：https://docs.flutter.dev/

Flutter の入門講座：https://www.youtube.com/watch?v=I6TpDuSFbTc&list=PLuLRJz1UnJzHX1dDN-jnaa7gQ3Av7eEmJ&index=1

