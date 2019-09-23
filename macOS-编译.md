## 依赖

[Homebrew](https://brew.sh/)

[nodejs](https://nodejs.org/)

[qt](https://www.qt.io/)

[appdmg](https://github.com/LinusU/node-appdmg)

```sh
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install node qt
npm install -g appdmg
```

## 命令
```sh
请先指定PATH路径
QT=<Install Path>

清理构建内容垃圾
sh ./build.sh clean

构建macosx 的 Release版本 指定Qt bin
sh ./build.sh macosx release $QT

构建macosx 的 debug版本 指定Qt bin
sh ./build.sh macosx debug $QT
```