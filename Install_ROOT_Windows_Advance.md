## Windowsセキュリティを無効にする

ROOTをビルドするフォルダをセキュリティの対象外にするとビルドが早くなるという報告があった。

Windowsセキュリティ(盾のマーク)->ウイルスと脅威の防止->設定の管理->除外の追加または削除->除外の追加->フォルダ

から、以下のフォルダを指定してOKとする

```
%LOCALAPPDATA%\Packages\CanonicalGroupLimited.Ubuntu18.04onWindows_79rhkp1fndgsc\LocalState\rootfs
```
## ROOTのビルド済みバイナリを使う

どうしても自分でビルド出来ない場合は、配布されているビルド済みバイナリを使う。ただし、
```
OpenGLを使うために必要なパッケージ5つ
mathmoreを使うために必要なパッケージ1つ
```
を除く他のパッケージ類はインストールしておく必要がある(と思う)。

インストール例:

```
$ sudo rm -rf /opt/root/6.20.04
$ sudo mkdir /opt/root
$ cd /opt/root/
$ sudo wget https://root.cern/download/root_v6.20.04.Linux-ubuntu18-x86_64-gcc7.5.tar.gz
$ sudo tar zxvf root_v6.20.04.Linux-ubuntu18-x86_64-gcc7.5.tar.gz
$ sudo mv root 6.20.04
$ sudo rm root_v6.20.04.Linux-ubuntu18-x86_64-gcc7.5.tar.gz
```

その後、[ROOT6をビルド・インストールする](https://github.com/ymap-team/ROOT2020/wiki/Install_ROOT_Windows#root6%E3%82%92%E3%83%93%E3%83%AB%E3%83%89%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B)の`~/.bashrc` にROOTのパスを通すため、以下のように追記する。から続ける。

## Windows Terminal

Windows側でまともな端末を使えるようになりつつある。まだプレビュー版。

https://github.com/microsoft/terminal/releases

「Win+R」からwtで起動できる。この設定は「アプリ実行エイリアス」で確認できる。

詳しい使い方:
https://www.atmarkit.co.jp/ait/articles/2003/09/news021.html

## ターミナル上のショートカット

https://qiita.com/akito/items/d09a2d5b36d4cf7bac6d

Ubuntuのデフォルトのターミナル bash を使う時のもの。覚えておくと便利

## pythonコマンドでpython3を呼ぶ

Windowsではpython3系をインストールすると、python.exeとしてインストールされるため、PATHを通せば`python`コマンドで呼ぶことができる。しかし、Linuxではパッケージ管理の経緯からpython3系は`python`コマンドではなく`python3`コマンドで呼ぶことになっている。Windowsと同じように`python`で`python3`を呼ぶには、`~/.bashrc`にエイリアスを書くのが良い

```sh
alias python=python3
alias pip=pip3
```

## bashの冗長なパス表記を短くする

`~/.bashrc` を以下のように修正すると良いらしい。参照 https://qiita.com/fugee/items/8ccd0439cf197cfce0aa
```sh
if [ "$color_prompt" = yes ]; then
#    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
     PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@:\[\033[01;34m\]\W\[\033[00m\]\$ '
else
#    PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
    PS1='${debian_chroot:+($debian_chroot)}\u@\W\$ '
fi
```

## Ubuntuを日本語化する

扱いやすいように、言語設定と、マニュアルを日本語化する。

https://qiita.com/valzer0/items/d7166a27c156b0699655

https://linuxfan.info/ubuntu-debian-ja-manpages

```
sudo apt install -y language-pack-ja-base language-pack-ja ibus-mozc
echo 'export LANG=ja_JP.UTF-8' >> ~/.bashrc
echo 'export LANGUAGE="ja_JP:ja"' >> ~/.bashrc
source ~/.bashrc
sudo apt install -y manpages-ja manpages-ja-dev
locale
# LANG=ja_JP.UTF-8 などとなってるはず
man apt
# 日本語での解説が出てくるはず
```

## ccmakeを使う

```
$ sudo apt install cmake-curses-gui
$ ccmake ../root-6.20.04 -DCMAKE_INSTALL_PREFIX=/opt/root/6.20.04
```