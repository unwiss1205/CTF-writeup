# GET aHEAD
## Description
Find the flag being held on this server to get ahead of the competition
```
http://xxx...
```
## solve
色選択ができるWebが開くので選択してみるとURLが
```
http://xxx... /index.php?
```
となります。index.phpを直接引いてきているのでflag.txt引けるのでは？と思い
```
http://xxx... /flag.txt
```
とするとflagが取れました。

## true solve
ちなみにほかの方のwriteupを見たところ想定解はターミナルを開いて
```
curl --head http://xxx...
```
とコマンドを打つとresponse headerを取得でき,そこにflagがあるらしいです。