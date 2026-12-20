## Android

* すでにAndroid Studioからプロジェクト新規作成すると、空のActivityがJetpackComposeになっていた。xmlとどちらかを選ぶ、とかない。
  * まだxml, Activity, Fragmentのサポートはあるが、これらから`JetpackCompose`の段階的リプレイスは大規模なプロジェクトで現実的だろうか。

1. [PostFromSwitch](./PostFromSwitch/) ... ストア公開中。NintendoSwitchと接続して、画像ファイルを端末にダウンロード
  * 現在は制作過程メモのみ


## iOS/WatchOS
* ManualSplash ... 手動スプラッシュ
  * iOSのスプラッシュ画面は、LaunchScreenで設定できるが、表示中に裏でロード（WebAPIでログインとか情報取得）したい場合、手製で画面を作成することになる。
* LocalLocalize ... アプリ内で言語指定するローカライズ
  * 最近はOSが、アプリごとに言語設定を分けてくれているのだけど、「アプリ内あるいはサービスでユーザー言語設定を管理したい」という要件のために、アプリ内で指定できる手段を探した。
  * 画像については、ファイル名で分けるしかないのだろうか。
  * `Localizable.strings`は、nullとEmpty Stringは、扱いが違う。nullの場合はキー名が採用されてしまう。どんな仕様だよ。
  * Empty Stringを意図的に定義するケースがあるが、これはXcode上でどう設定すればいいのだろう。テキストエディタでできるが、少々めんどうくさい。
* MyTime ... AppleWatchとiOSとの連携
  * AppleWatchとiPhone間の通信を試す。iPhoneからはWatchのアクティブ状態を期待してはいけないが、Watchから送った時は、iPhoneはすぐに目覚めて受け取るらしい。
  * 確かにiPhoneの電源が切れたら連携が取れなくなって、そのときは通信エラーになるだろう。
* TACSample ... TCAアーキテクチャでサンプルプログラムを作ってみたもの
  * 郵便番号入力からWebAPIを用いて、結果が来たらデータを変換して表示を更新する
  * ネットワーク異常系までは書いていない
  

### bucket list やりたいことリスト
* [ ] SwiftUIで、全画面モーダル
* [ ] SwiftUIで、ボトムナビメニュー
* [ ] AppleWatchでちょっと違う時計()
* [ ] 自分のアイコン画像作成
* [ ] 端末カメラによる画像スキャン
* [ ] Switchで𝕏連携が終わるので、もっと楽に連携する手段構築
* [ ] iOSで写真参照制限した場合、それを選ぶ画面、用意されてないのか…用意したい

### What want to know 知りたいこと
* [ ] プッシュ通知関連と、単体テストする環境があるか
