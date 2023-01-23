つまずきメモ：

1. Google Books APIのサムネイル画像URLが`https`ではなく`http`なのでPicassoライブラリを用いて画像表示するときにデフォルトだと失敗する
https://github.com/square/picasso/issues/1896#issuecomment-493149530

2. 楽天BooksBookAPIのレスポンをMoshi使ってパースするときに実際のキーと異なるオブジェクト名をつけると`@Json`アノテーションだけでは正常にパースされない
https://stackoverflow.com/a/56061410