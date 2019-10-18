TL;DR

```sh
sudo add-apt-repository "ppa:beineri/opt-qt-5.12.3-xenial" -y
sudo add-apt-repository "ppa:ubuntu-toolchain-r/test" -y
sudo apt update
sudo apt install -y libglew-dev libglfw3-dev build-essential network-manager-dev libgl1-mesa-dev
sudo apt install gcc-9 g++-9 qt512-meta-full
export CC=gcc-9
export CXX=g++-9
export QT="/opt/qt512"
source ${QT}/bin/qt512-env.sh
export CPLUS_INCLUDE_PATH="/usr/include/NetworkManager"
git clone https://github.com/NSS-Studio/NDR_Client.git
cd NDR_Client
chmod +x ./build.sh
wget -c https://github.com/probonopd/linuxdeployqt/releases/download/continuous/linuxdeployqt-continuous-x86_64.AppImage
chmod +x linuxdeployqt-continuous-x86_64.AppImage
export PATH=`pwd`:$PATH
./build.sh debian release /opt/qt512
```

## 依赖

|[Ubuntu 16.04](https://ubuntu.com)|[qt 5.12.x](https://www.qt.io/download/)|[linuxdeployqt](https://github.com/probonopd/linuxdeployqt)|
| -- | -- | -- |


## 安装依赖

```sh
sudo add-apt-repository "ppa:beineri/opt-qt-5.12.3-xenial" -y
sudo add-apt-repository "ppa:ubuntu-toolchain-r/test" -y
sudo apt update
sudo apt install -y libglew-dev libglfw3-dev build-essential network-manager-dev libgl1-mesa-dev
sudo apt install gcc-9 g++-9 qt512-meta-full
wget -c https://github.com/probonopd/linuxdeployqt/releases/download/continuous/linuxdeployqt-continuous-x86_64.AppImage
chmod +x linuxdeployqt-continuous-x86_64.AppImage
```

## 命令
```sh
请先指定PATH路径
QT=<Install Path>

清理构建内容垃圾
sh ./build.sh clean

构建Ubuntu 的 Release版本 指定Qt bin
sh ./build.sh debian release $QT

构建Ubuntu 的 debug版本 指定Qt bin
sh ./build.sh debian debug $QT
```