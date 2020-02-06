|インスタンス|   関数名   | 型 |    説明    | 単位|備考|
|----|----|----|----|----|----|
|loca.*|GetX()|float|機体の現在のX座標を返す。|m| デフォルトは電源投入時0|
|loca.*|GetY()|float|機体の現在のY座標を返す。|m| |
|loca.*|GetYaw()|float|機体の現在のyaw角度を返す。|rad|反時計が正 |
|loca.*|SetIntialPosition(float x,float y)|float|機体のフィールド上の初期位置を設定する|m| |
|loca.*|SetEncoderModef(float x_of_y,float y_of_x)|float|機体中心からのズレを設定する<br>x_of_y:YエンコーダのX方向のズレ<br>y_of_x:XエンコーダのY方向のズレ|m| |
|loca.*| SetDiameter(float d)|float|接地エンコーダの直径を設定|m|デフォルト:0.048 |