技術書同人誌博覧会
https://gishohaku.dev/

プリンを見守る技術～M5Cameraで作るセキュアな世界～

・M5Cameraのセットアップ
・M5Cameraの画像をM5Stackで表示する
・M5Cameraの画像をMqttで送信する
・esp-whoで顔を検出する。
・M5Cameraの画像をラズベリーパイで受信する
・

・M5Cameraとは
PSRAMとイメージセンサOV2640を搭載した、ESP32ベースの小型カメラユニットです。Arduino IDEを使ってプログラムすることもできます。
M5Stackが発売しています。
小型でつかいやすいカメラです
M5Camera Type A と Type Bがあります。日本のスイッチサイエンスで取り扱っているものは、Type Bです。


・M5Cameraの開発環境のインストール
<https://robotzero.one/esp32-cam-arduino-ide/>


・写真を保存する
・写真をWEBで公開する
「ファイル」 ->「スケッチ例」 -> 「ESP32」 -> 「Camera」 -> 「CameraWebServer」

・M5Cameraの画像をラズベリーパイで受信する
https://qiita.com/nnn112358/items/a4b0b8f2c6dbea2ecb74

・写真をLINEに投稿する→プリンを守る技術
・M5Cameraの画像をM5Stackで表示する→プリンを守る技術
・M5Cameraの画像をMqttで送信する
・esp-whoで顔を検出する。
https://robotzero.one/esp-who-recognition-with-names/
https://robotzero.one/esp32-face-door-entry/



・QRコードを検出する。



ーーー
***


CameraWebServer
https://github.com/espressif/arduino-esp32/tree/master/libraries/ESP32/examples/Camera/CameraWebServer

ESP32-CAM（ardunio）ビートオートテイク写真、並流ストリーム及び物品解決オブジェクト
https://youyouyou.pixnet.net/blog/post/119645859-esp32-cam%28ardunio%29%E6%8B%8D%E7%85%A7auto-take-picture%E3%80%81%E4%B8%B2%E6%B5%81stream%E5%8F%8A

gr-lychee+MQTT
https://github.com/hirotakaster/gr-lychee/blob/master/mqtt/mqtt.ino

Google Drive APIのクライアントキーとクライアントシークレットを取得すればGoogle Driveに撮影した画像をアップロードできるやつ。
https://github.com/jitenshap/m5camera-arduino-googleDrive

ESP32からメールを送る
https://kerikeri.top/posts/2017-04-08-esp32-mail/


ESP-EYE
https://www.espressif.com/en/products/hardware/esp-eye/overview

ESP32 Timeライブラリを作りました
https://kerikeri.top/posts/2017-08-29-hugo-migration/


魚眼レンズ付きのESP32デバイス(TTGO-Camera)からslackに垂れ流す
https://qiita.com/ikegam1/items/f9a9351bb7d325b02ed3

BIGIOT_UpdateImage
https://github.com/LilyGO/ESP32-Camera/blob/master/examples/BIGIOT_UpdateImage/BIGIOT_UpdateImage.ino

ESP HOME 
https://esphome.io/api/classesphome_1_1esp32__camera_1_1_camera_image.html

Face Detection and Recognition with ESP-EYE
https://github.com/espressif/esp-who/tree/master/examples/single_chip/recognition_solution

https://www.thaieasyelec.com/article-wiki/category/embedded-electronics-application.html