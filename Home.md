## Coding rule
- [主に参考にするサイト？](https://kotlinlang.org/docs/coding-conventions.html#function-names)

## Android 実機の adb wifi 接続できない
1. wifi　を切る
2. デベロッパーツールの wifi コネクトから、PC の設定を削除
3. adb kill-server
4. adb devices (adb server が立ち上がる)
5. Android の wifi を復活させる
6. adb pair .... で再度 PC とコネクトする

