TL;DR

```sh
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install node qt git
npm install -g appdmg
git clone https://github.com/NSS-Studio/NDR_Client.git
cd NDR_Client
chmod +x ./build.sh
./build.sh macosx release /usr/local/opt/qt 
```

桌面上就有了一个打包好的dmg 就可以安装使用了

## 依赖

|[Homebrew](https://brew.sh/)|[nodejs](https://nodejs.org/)|[qt](https://www.qt.io/)|[git](https://git-scm.com/)|[appdmg](https://github.com/LinusU/node-appdmg)|
| -- | -- | -- | -- | --|

## 安装依赖
```sh
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install node qt git
npm install -g appdmg
```

## 命令

```sh
清理构建内容垃圾
sh ./build.sh clean

构建macosx 的 Release版本 指定Qt bin
sh ./build.sh macosx release /usr/local/opt/qt

构建macosx 的 debug版本 指定Qt bin
sh ./build.sh macosx debug /usr/local/opt/qt
```