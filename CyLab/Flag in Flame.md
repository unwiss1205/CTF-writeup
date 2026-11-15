# Flag in Flame
## Description
The SOC team discovered a suspiciously large log file after a recent breach. When they opened it,
they found an enormous block of encoded text instead of typical logs.
Could there be something hidden within? Your mission is to inspect the resulting file and reveal the real purpose of it.
The team is relying on your skills to uncover any concealed information within this unusual log. Download the encoded data here: Logs Data.
Be prepared—the file is large, and examining it thoroughly is crucial.

日本語訳(google翻訳より)
```
SOCチームは、最近の侵害事件の後、不審なほど大きなログファイルを発見しました。
ファイルを開くと、通常のログではなく、巨大なエンコードされたテキストブロックが見つかりました。何か隠されているのでしょうか？
あなたの任務は、このファイルを調査し、その真の目的を明らかにすることです。
チームは、この異常なログに隠された情報を解明するために、あなたのスキルを頼りにしています。
エンコードされたデータは、こちらからダウンロードしてください：ログデータ。準備してください。
ファイルサイズが大きいため、徹底的に調査することが重要です。
```

## solve
どうやらエンコードされているらしいのでBase64あたりでデコードしてみるも特にわかりやすい文字列もなく躓いたのでHintみたら
どうやらBase64でデコードした後画像ファイルにする必要があるらしいので,
```
base64 -d logs.txt > output.jpg
```
とかやってみるとなんかよくわからん画像と文字列が画像ファイルで出てきたので,この文字列を何とかする。
```
61636164656D797B666F72656E736963735F616E616C797369735F69735F616D617A696E675F32303433646264317D
```
普通にHexでデコードできたので解けた。
```
academy{forensics_analysis_is_amazing_2043dbd1}
```