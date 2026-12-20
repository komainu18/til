## PostFromSwitch ... NintendoSwitchと接続して、画像ファイルを端末にダウンロード

* [公開中](https://play.google.com/store/apps/details?id=jp.komainu.ya.postfromswitch&pcampaignid=web_share)
  * Android 10以上。3歳以上。
  * Wi-FiとカメラとニンテンドーSwitchが必要

### 以下、当時の制作過程メモ

* WebViewでindex.htmlを読ませて、画像URLをリスト保持する。
* DownloadManagerはなぜか起動しなかったので、素直にInputStreamでダウンロードした。
* `WifiNetworkSuggestion`で接続できたが、P2Pは`WifiNetworkSpecifier`を使ったほうがいいらしいので置き換える
* `connectivityManager.unregisterNetworkCallback(this)`で解除できるらしい？
* HashTag
  * 追加・編集・削除
  * タグ名、使用回数、紐付きそうなID
* TCAはSwiftUIだったか。JetpackComposeはStateとViewModelを素直に用いていく、何アーキテクチャとすればいいのか。
  * 「Ha! Ha! ViewModelは使わない方がいい」と海外の人は言っているが、DIどうするんだ。なぜかContextをinjectがうまくいかない。むしろ「そんなところでContextに依存させるなよ」ってことか。
  * -> `koin`から`hilt`に変えたらできた。詳しい原因は覚えていない。
