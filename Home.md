### 雑なメモ
* [株式会社 HORI | ワイヤレスホリパッド for Nintendo Switch グレー](https://hori.jp/products/nsw/wireless_horipad_gray_type_c/) これでテストした
* [Wireless HORIPAD (Grey) for Nintendo Switch](https://hori.co.uk/wireless-horipad-grey-for-nintendo-switch/) 同じじゃないかな
* [dekuNukem/Nintendo_Switch_Reverse_Engineering: A look at inner workings of Joycon and Nintendo Switch](https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering)

### BT接続時の標準ボタン割り付け
    1 = B
    2 = A
    3 = Y
    4 = X
    5 = L
    6 = R
    7 = ZL
    8 = ZR
    9 = -
    10 = +
    11 = SL
    12 = SR
    13 = HOME
    14 = CAPTURE
    15 = 
    16 = 


### 
	Starting server on 127.0.0.1:26760
	All systems go
	Pro controller connected.
	Subcommand 0x38 sent. Data: 0x18 01 FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
	Rumble data Recived: DS4
	Response ID 0x3F. Data: 0x00 00 08 90 79 AF 72 30 77 1F 7E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Response ID 0x3F. Data: 0x00 00 08 90 79 AF 72 30 77 2F 7E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Response ID 0x3F. Data: 0x00 00 08 A0 79 9F 72 40 77 2F 7E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	Subcommand 0x30 sent. Data: 0x01 
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	Subcommand 0x40 sent. Data: 0x01 
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	Subcommand 0x48 sent. Data: 0x01 
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	Subcommand 0x03 sent. Data: 0x30 
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	Done with init.
	Subcommand 0x38 sent. Data: 0x10 01 FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	Starting poll thread.
	SendRumble
	Dropped.
	Connection lost. Is the Joy-Con connected?
	Removed dropped controller. Can be reconnected.

### BlinkHomeLight 無効化後
	Starting server on 127.0.0.1:26760
	All systems go
	Pro controller connected.
	Subcommand 0x30 sent. Data: 0x01 
	Rumble data Recived: DS4
	Response ID 0x3F. Data: 0x00 00 08 A0 79 BF 72 10 77 3F 7E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Response ID 0x3F. Data: 0x00 00 08 80 79 AF 72 30 77 1F 7E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Response ID 0x3F. Data: 0x00 00 08 A0 79 BF 72 30 77 2F 7E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Response ID 0x21. Data: 0xD9 80 00 00 00 9A 47 8D 72 C7 81 00 80 30 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Subcommand 0x40 sent. Data: 0x01 
	Response ID 0x3F. Data: 0x00 00 08 90 79 BF 72 30 77 2F 7E 00 80 30 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Response ID 0x21. Data: 0xDF 80 00 00 00 98 37 8D 72 D7 81 00 80 40 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Subcommand 0x48 sent. Data: 0x01 
	Response ID 0x3F. Data: 0x00 00 08 90 79 BF 72 20 77 2F 7E 00 80 40 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Response ID 0x21. Data: 0xE5 80 00 00 00 98 47 8D 71 C7 81 00 80 48 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Subcommand 0x03 sent. Data: 0x30 
	Response ID 0x3F. Data: 0x00 00 08 80 79 9F 72 10 77 3F 7E 00 80 48 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Response ID 0x21. Data: 0xEB 80 00 00 00 97 47 8D 72 C7 81 00 80 03 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Done with init.
	Subcommand 0x38 sent. Data: 0x10 01 FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
	Response ID 0x30. Data: 0xEE 80 00 00 00 97 37 8D 71 C7 81 00 9F FF B4 FE B3 0F 03 00 F5 FF F8 FF A1 FF B3 FE B3 0F 02 00 F5 FF F8 FF A3 FF B5 FE B1 0F 02 00 F4 FF F9 FF 
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	No response.
	Starting poll thread.
	Rumble data sent: 10 05 00 01 40 40 00 01 40 40 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Dropped.
	Connection lost. Is the Joy-Con connected?
	Removed dropped controller. Can be reconnected.

### SetHomeLight 無効化後（たぶん）
	Starting server on 127.0.0.1:26760
	All systems go
	Pro controller connected.
	Subcommand 0x30 sent. Data: 0x01 
	Response ID 0x3F. Data: 0x00 00 08 C0 7A BF 79 F0 79 3F 7B 00 80 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Response ID 0x3F. Data: 0x00 00 08 B0 7A FF 79 10 7A 2F 7B 00 80 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Response ID 0x3F. Data: 0x00 00 08 C0 7A AF 79 10 7A 1F 7B 00 80 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Response ID 0x21. Data: 0x1C 80 00 00 00 AD 57 86 A1 F7 84 00 80 30 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Subcommand 0x40 sent. Data: 0x01 
	Response ID 0x3F. Data: 0x00 00 08 B0 7A AF 79 10 7A 2F 7B 00 80 30 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Response ID 0x21. Data: 0x22 80 00 00 00 AC 47 86 A1 F7 84 00 80 40 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Subcommand 0x48 sent. Data: 0x01 
	Response ID 0x3F. Data: 0x00 00 08 C0 7A 9F 79 20 7A 2F 7B 00 80 40 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Response ID 0x21. Data: 0x28 80 00 00 00 AC 57 86 A0 E7 84 00 80 48 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Subcommand 0x03 sent. Data: 0x30 
	Response ID 0x3F. Data: 0x00 00 08 C0 7A AF 79 00 7A 1F 7B 00 80 48 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Response ID 0x21. Data: 0x2E 80 00 00 00 A9 57 86 A2 D7 84 00 80 03 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
	Done with init.
	Starting poll thread.

* スティックを調整したらとりあえず動いたが、スイッチの割り付けがあってるかはわからない。
* ジャイロはどうやったら有効になるのか調査が必要。
* ジャイロも0除算だった。動いた。
* スティックのセンターがずれてるのが気になる、個体差？
* もとのプログラムに影響しないようになってなかったｗｗｗｗｗｗｗｗｗｗｗｗｗｗｗｗｗｗｗｗｗｗｗ
* 今ログを見返してみると subcommand 0x38 に対応してないからっぽいな

