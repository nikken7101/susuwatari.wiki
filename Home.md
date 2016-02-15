# 開発ノート

## サーボモータデバイスID取得

参考: Raspberry Pi でI2C: 温度センサーを使う - 猫ぱーんち！ http://d.hatena.ne.jp/penkoba/20131215/1387119945

```
$ sudo /usr/sbin/i2cdetect -y 0
```
or
```
$ sudo /usr/sbin/i2cdetect -y 1
```


## ライブラリ等セットアップ方法

```
$ sudo apt-get install i2c-tools
$ npm install i2c
$ npm install pca9685
```


## コマンドノート

```
$ npm install microphone
```
g++ 4.8 以上じゃないとインストールできないぽい。
今回のRaspberry Pi は g++ 4.6.3。
https://github.com/TooTallNate/node-lame/issues/58


microphone-streamはブラウザじゃないとダメ？
node.jsでは動かないぽい。
https://www.npmjs.com/package/microphone-stream


音声入力を標準出力で出す。
```
$ arecord -D plughw:0,0 -f S16_LE -r 44100    (signed ステレオ16bit リトルエンディアン)
$ arecord -D plughw:0,0 -f U8 -r 44100   (unsigned モノラル8bit リトルエンディアン？)
```
参考: http://netbuffalo.doorblog.jp/archives/5064702.html


ビート分類実行！
```
$ arecord -D plughw:0,0 -f U8 -r 44100 | node beat.js
$ arecord -D plughw:0,0 -f U8 -r 44100 | node servo_beat.js
```


## SG-90 パルス

![SG-90_pulse.jpg](https://raw.githubusercontent.com/nikken7101/susuwatari/master/images/SG-90_pulse.jpg)


## チャネルマッピング

![channel_mapping.jpg](https://raw.githubusercontent.com/nikken7101/susuwatari/master/images/channel_mapping.jpg)


## オーディオ (音声入力) セッティング

![audio_setting.jpg](https://raw.githubusercontent.com/nikken7101/susuwatari/master/images/audio_setting.jpg)