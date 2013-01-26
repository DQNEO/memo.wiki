## サンプルコード
https://gist.github.com/4641070

## ソースコード解読

処理の実体は
AmazonS3::authenticate -> RequestCore -> curl > libcurl
