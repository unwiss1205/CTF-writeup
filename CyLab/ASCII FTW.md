# ASCII FTW
## Description
This program has constructed the flag using hex ascii values. Identify the flag text by disassembling the program. 
You can download the file from here.

日本語訳(google翻訳より)
```
このプログラムは、16進数のASCII値を用いてフラグを構築しています。
プログラムを逆アセンブルして、フラグの文字列を特定してください。
ファイルはこちらからダウンロードできます。
```

## solve
問題文的に逆アセンブルしてほしいらしいのでghidraに突っ込む。
ASCIIとか言ってるので16進数あたりで探すかなと思ってSearchからProgram Textで{}の16進数が7b7dなので7bあたりで探すと、
```
        00101184 c6 45 d0 61     MOV        byte ptr [RBP + local_38],0x61
        00101188 c6 45 d1 63     MOV        byte ptr [RBP + local_37],0x63
        0010118c c6 45 d2 61     MOV        byte ptr [RBP + local_36],0x61
        00101190 c6 45 d3 64     MOV        byte ptr [RBP + local_35],0x64
        00101194 c6 45 d4 65     MOV        byte ptr [RBP + local_34],0x65
        00101198 c6 45 d5 6d     MOV        byte ptr [RBP + local_33],0x6d
        0010119c c6 45 d6 79     MOV        byte ptr [RBP + local_32],0x79
        001011a0 c6 45 d7 7b     MOV        byte ptr [RBP + local_31],0x7b
        001011a4 c6 45 d8 41     MOV        byte ptr [RBP + local_30],0x41
        001011a8 c6 45 d9 53     MOV        byte ptr [RBP + local_2f],0x53
        001011ac c6 45 da 43     MOV        byte ptr [RBP + local_2e],0x43
        001011b0 c6 45 db 49     MOV        byte ptr [RBP + local_2d],0x49
        001011b4 c6 45 dc 49     MOV        byte ptr [RBP + local_2c],0x49
        001011b8 c6 45 dd 5f     MOV        byte ptr [RBP + local_2b],0x5f
        001011bc c6 45 de 49     MOV        byte ptr [RBP + local_2a],0x49
        001011c0 c6 45 df 53     MOV        byte ptr [RBP + local_29],0x53
        001011c4 c6 45 e0 5f     MOV        byte ptr [RBP + local_28],0x5f
        001011c8 c6 45 e1 45     MOV        byte ptr [RBP + local_27],0x45
        001011cc c6 45 e2 41     MOV        byte ptr [RBP + local_26],0x41
        001011d0 c6 45 e3 53     MOV        byte ptr [RBP + local_25],0x53
        001011d4 c6 45 e4 59     MOV        byte ptr [RBP + local_24],0x59
        001011d8 c6 45 e5 5f     MOV        byte ptr [RBP + local_23],0x5f
        001011dc c6 45 e6 33     MOV        byte ptr [RBP + local_22],0x33
        001011e0 c6 45 e7 36     MOV        byte ptr [RBP + local_21],0x36
        001011e4 c6 45 e8 38     MOV        byte ptr [RBP + local_20],0x38
        001011e8 c6 45 e9 46     MOV        byte ptr [RBP + local_1f],0x46
        001011ec c6 45 ea 42     MOV        byte ptr [RBP + local_1e],0x42
        001011f0 c6 45 eb 36     MOV        byte ptr [RBP + local_1d],0x36
        001011f4 c6 45 ec 43     MOV        byte ptr [RBP + local_1c],0x43
        001011f8 c6 45 ed 31     MOV        byte ptr [RBP + local_1b],0x31
        001011fc c6 45 ee 7d     MOV        byte ptr [RBP + local_1a],0x7d
```
とてつもなく怪しい16進数見っけたので解読すると
```
academy{ASCII_IS_EASY_368FB6C1}
```
flagを発見