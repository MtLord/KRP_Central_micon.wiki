近藤科学のサーボモータはシリアル通信により命令を送る。セントラルにICS変換基板を取り付けることでコマンドを送ることができるようになる。モータ一つ一つにID番号を設定することができるので1つの配線で済む。

|インスタンス|   関数名   | 型 |    説明    | 単位|備考|
|----|----|----|----|----|----|
|KoServo|SetAngle(uint8_t id,float angle)|　|id:ID動かしたいモータのID番号<br>angle:動いてほしい角度を設定する|deg| 中央が0度。-135°~135°|
|KoServo|SetSpeed(uint8_t id,uint8_t spData)|　|spData:動作スピードを設定する|deg| 1~127。デフォルト:127|
|KoServo|SetStretch(uint8_t id,uint8_t stData)|　|stData:モータの保持特性を設定する。数値を下げるとバネのように柔らかくなる。|deg| 1~127。デフォルト:127|
