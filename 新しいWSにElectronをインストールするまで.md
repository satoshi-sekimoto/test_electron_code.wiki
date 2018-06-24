Electronをいじりたいので、入れていろいろしました

導入については書籍「Electronではじめるアプリ開発」に従います。

あとは適宜ネットの情報を見ながら飽きるまで

[Electron 入門](https://gist.github.com/umamichi/ff5b812caf1466c2c2e5768b7837a1e7)

## 目次
- [覚書](#oboegaki)
- [Node.jsをインストール（書籍2-1）](#nodejs_install)
- [アプリケーション作成の準備（書籍2-2）](#appprep)
- [Hello world](#helloworld)
- [いい感じのサンプル？](#samples)
    - [サンプルの中身](#samplecontent)
- [git commandを入れる](#install_git)



<h1 id="oboegaki">覚書</h1>　
マシン名：sheratan(192.168.12.20)

## emacsで日本語を使う  
* Ctrl-\ をすると、下に「Input method:」と出るので、「Japanese」とうつ
* すると、下にAあと出るようになるので、日本語が打てるようになる。
* 以降はCtrl-\ で切り替え可能。Emacsを閉じるまで有効


<h1 id="nodejs_install">Node.jsをインストール（書籍2-1）</h1>　
早速Linuxの方法は書籍に書いていないので、以下のページを参考にした。

[結局のところ node.js をサーバーにインストールするにはどうやればいいのか？](http://moro-archive.hatenablog.com/entry/2015/07/27/225747)

```
[root@sheratan ~]#　yum install nodejs np, --enablerepo=epel

＜なんかいっぱい出てくる＞

[root@sheratan ~]#　npm install -g n

usr/bin/n -> /usr/lib/node_modules/n/bin/n
/usr/lib
\u2514\u2500\u2500 n@2.1.12 

[root@sheratan ~]#　n stable

     install : node-v10.4.1
       mkdir : /usr/local/n/versions/node/10.4.1
       fetch : https://nodejs.org/dist/v10.4.1/node-v10.4.1-linux-x64.tar.gz
######################################################################## 100.0%
   installed : v10.4.1
```

とりあえず導入完了？


<h1 id="appprep">アプリケーション作成の準備（書籍2-2）</h1>　

```
[root@sheratan ~]# mkdir electron_test
[root@sheratan ~]# cd electron_test/
[root@sheratan electron_test]# npm init
This utility will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sensible defaults.

See `npm help json` for definitive documentation on these fields
and exactly what they do.

Use `npm install <pkg> --save` afterwards to install a package and
save it as a dependency in the package.json file.

Press ^C at any time to quit.
name: (electron_test) 
version: (1.0.0) 
description: This is test　←ここ打ち込んだ
entry point: (index.js) main.js　←ここ打ち込んだ
test command: 
git repository: 
keywords: 
author: MOTUO　←ここ打ち込んだ
license: (ISC) 
About to write to /root/electron_test/package.json:

{
  "name": "electron_test",
  "version": "1.0.0",
  "description": "This is test",
  "main": "main.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "MOTUO",
  "license": "ISC"
}
Is this ok? (yes) yes　←ここ打ち込んだ

```

で、

```
[root@sheratan electron_test]# npm install electron@<最新版のバージョン> --save-dev
> electron@2.0.3 postinstall /root/electron_test/node_modules/electron
> node install.js

Downloading SHASUMS256.txt
[============================================>] 100.0% of 5.33 kB (5.33 kB/s)
electron_test@1.0.0 /root/electron_test

＜なんかいっぱいでる＞

npm WARN electron_test@1.0.0 No repository field.

[root@sheratan electron_test]# ls
node_modules  package.json
```

最新版と思しきバージョンは[Electron.org](https://electronjs.org/)で調べた。
Warnは出るが、とりあえずOK？

とりあえず起動しようとしたが、うまくいかずライブラリがないとかなんとか。

[このページ](http://neetingnow.hatenablog.jp/entry/2015/06/09/144528)を見てトライ
```
[root@sheratan electron_test]# ./node_modules/.bin/electron
/root/electron_test/node_modules/electron/dist/electron: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory

[root@sheratan electron_test]# yum provides */libXss.so.1
Loaded plugins: fastestmirror, langpacks
Loading mirror speeds from cached hostfile
 * base: ftp.riken.jp
 * epel: ftp.riken.jp
 * extras: ftp.riken.jp
 * updates: ftp.riken.jp
base/7/x86_64/filelists_db                               | 6.9 MB     00:00     
epel/x86_64/filelists                                    |  10 MB     00:00     
extras/7/x86_64/filelists_db                             | 524 kB     00:00     
updates/7/x86_64/filelists_db                            | 1.5 MB     00:00     
libXScrnSaver-1.2.2-6.1.el7.i686 : X.Org X11 libXss runtime library
Repo        : base
Matched from:
Filename    : /usr/lib/libXss.so.1



libXScrnSaver-1.2.2-6.1.el7.x86_64 : X.Org X11 libXss runtime library
Repo        : base
Matched from:
Filename    : /usr/lib64/libXss.so.1



[root@sheratan electron_test]# yum install libXScrnSaver
Loaded plugins: fastestmirror, langpacks
Loading mirror speeds from cached hostfile
 * base: ftp.riken.jp
 * epel: ftp.riken.jp
 * extras: ftp.riken.jp
 * updates: ftp.riken.jp
Resolving Dependencies
--> Running transaction check
---> Package libXScrnSaver.x86_64 0:1.2.2-6.1.el7 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package               Arch           Version                Repository    Size
================================================================================
Installing:
 libXScrnSaver         x86_64         1.2.2-6.1.el7          base          24 k

Transaction Summary
================================================================================
Install  1 Package

Total download size: 24 k
Installed size: 40 k
Is this ok [y/d/N]: y
Downloading packages:
libXScrnSaver-1.2.2-6.1.el7.x86_64.rpm                     |  24 kB   00:00     
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : libXScrnSaver-1.2.2-6.1.el7.x86_64                           1/1 
  Verifying  : libXScrnSaver-1.2.2-6.1.el7.x86_64                           1/1 

Installed:
  libXScrnSaver.x86_64 0:1.2.2-6.1.el7                                          

Complete!
```

再度挑戦。今回はなんか出てきたのでOK。☓で閉じれば戻ってこられる

```
[root@sheratan electron_test]# ./node_modules/.bin/electron

  Electron 2.0.3 - Build cross platform desktop apps with JavaScript, HTML, and CSS
  Usage: electron [options] [path]

  A path to an Electron app may be specified. It must be one of the following:
    - index.js file.
    - Folder containing a package.json file.
    - Folder containing an index.js file.
    - .html/.htm file.
    - http://, https://, or file:// URL.

  Options:
    -d, --default         Run the default bundled Electron app.
    -i, --interactive     Open a REPL to the main process.
    -r, --require         Module to preload (option can be repeated).
    -v, --version         Print the version.
    -a, --abi             Print the Node ABI version.
```

<h1 id="helloworld">Hello world</h1>　
Hello worldを作る。node_modules/のあるディレクトリに以下を作成する。

* main.js   
* index.html    
* run.sh    

### main.js
```
const {app, BrowserWindow} = require("electron");
let win;
function createWindow(){
    win = new BrowserWindow({ width: 800, height: 600});
    win.loadURL(`file://${__dirname}/index.html`);
    win.on("closed", () => { win = null; });
}
app.on("ready", createWindow);
app.on("window-all-closed", () => {
    if (process.platform !== "darwin"){
        app.quit();
    }
});
app.on("activate", () => {
    if (win === null){
        createWindow();
    }
});
```

### index.html
```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>My first Electron</title>
  </head>
  <body>
    <h1>Hello Electron MOTUO</h1>
  </body>
</html>
```

### run.sh
```
#!/bin/bash
node_modules/.bin/electron .
```

で、

```
[root@sheratan electron_test]# chmod 755 run.sh
[root@sheratan electron_test]# ./run.sh
```
で動くはず

<h1 id="samples">いい感じのサンプル？</h1>　

[Electronのサンプルアプリ集（electron-sample-apps）](https://github.com/hokein/electron-sample-apps)とか

Electronを動かすコマンドとして、上で
```
node_modules/.bin/electron .
```

として、その階層に直接main.jsなどをおいていたが、さすがに使い勝手が悪いので、シンボリックリンクを試したところ以下の構成で動くことがわかった。

```
[root@sheratan electron_test]# ls
electron         index.html   main.js   node_modules  run.sh
electron-sample  index.html~  main.js~  package.json  run.sh~
[root@sheratan electron_test]# ls -lrt
total 40
drwxr-xr-x. 147 root root 4096 Jun 22 07:15 node_modules
-rw-r--r--.   1 root root  278 Jun 22 07:15 package.json
-rw-r--r--.   1 root root  114 Jun 22 07:43 index.html~
-rw-r--r--.   1 root root  167 Jun 22 07:44 index.html
-rw-r--r--.   1 root root  448 Jun 22 07:46 main.js~
-rw-r--r--.   1 root root   42 Jun 22 11:18 run.sh~
-rwxr-xr-x.   1 root root   41 Jun 22 11:18 run.sh
-rw-r--r--.   1 root root  448 Jun 22 12:09 main.js
lrwxrwxrwx.   1 root root   26 Jun 22 21:29 electron -> node_modules/.bin/electron　←リンク貼ってる
drwxr-xr-x.  23 root root 4096 Jun 22 21:29 electron-sample
```
でelectron-sampleの中に
```
[root@sheratan electron-sample]# ls
camera              helloworld-sharedobj        power-save-blocker
client-certificate  LICENSE                     printing
cookies             LICENSE.chrome-app-samples  README.md
crash-report        LICENSE.chromium            service-worker
desktop-capture     menus                       spell-check
electron            mini-code-editor            tray
file-explorer       mp3-encoder                 webgl
frameless-window    notifications               webview
helloworld          pepper-flash-plugin
```

みたいに色々入っていて、でそれぞれのサンプルプログラムの中で、
```
[root@sheratan helloworld]# ls -lrt
total 12
-rw-r--r--. 1 1000044 1000000  22 Jun 22 21:23 index.html
-rw-r--r--. 1 1000044 1000000 235 Jun 22 21:23 main.js
-rw-r--r--. 1 1000044 1000000  76 Jun 22 21:23 package.json
lrwxrwxrwx. 1 root    root     14 Jun 22 21:29 electron -> ../../electron　←リンク貼ってる
```

のようにして、

```
[root@sheratan helloworld]# ./electron .
```

とすれば普通に動いた！

<h2 id="samplecontent">サンプルの中身</h2>　

### helloworld
ただのHello world

### helloworld-sharedobj
Hello worldで、main.jsに書かれたバージョン情報をindex.htmlに表示する

### crash-report
クラッシュレポートの出し方？ボタン押すとなんか文字がターミナルに出る

### desktop-capture
現在の状態をCaptureできる。画面の更新に仕方とか？

### notification
ボタンを押すと、多分OS依存のお知らせWindowを出す

### frameless-window
ボタン・トグルの使い方、後付でタイトルバーがつけられる。PNG画像を一緒に使ってみたりとか

### menus
右クリックメニューの出し方がわかる。及びちょっとしたアクションもわかる

### file-explorer
ファイルエクスプローラ。ファイルを開く時に使えそう

### mini-code-editor
簡易的なテキストエディタ。順番に文字を表示したり、編集したりの技術にはいい？

### printing
印刷を呼び出したり、PDFにしたり、別Window開いたり色々できそう

### pepper-flash-plugin
ElectronでのPepper flash pluginの使い方がわかるらしい

### webgl
This is the most basic application that one can create, using WebGL capabilities. It loads a (cool) 3D model from a JSON file and allows for model rotation and camera zooming, based on mouse movements.とのこと

JSONファイルから３Dを読んで、WebGLを使ってマウスで３Dな動きを見せてくれるらしい


### power-save-blocker
Poweroffを阻害するトレイアプリらしい

### tray
多分Trayに何かを出すやつなんだろうけど、SheratanではTrayがないからわからない

### service-worker
登録済みの人には違う挙動を見せるようにする？



### webview
簡易的なWebブラウザ



### camera
まだ動かない

### client-certificate
多分RSAを使った認証の部分に関することができる。

### cookies
cookieデータが見られるらしい？

### mp3-encoder
wavファイルをMP３にエンコードできるらしい

### spell checker
よくわからん


<h1 id="install_git">git commandを入れる</h1>　

詳しいWikiはElectron用に書きたくなってきたので、gitコマンドを入れて準備することに

[CentOSに最新版のGitをインストール・アップデートする方法](http://www.task-notes.com/entry/20150622/1434942000)
に従ってインストールしてみる。このページのクソなところは、一番上のものは失敗だということ。

gitの最新バージョンは[ここ](https://mirrors.edge.kernel.org/pub/software/scm/git/)のgit-#.#.#.tar.xz が最新のものをみる

```
[root@sheratan ~]# yum -y install curl-devel expat-devel gettext-devel openssl-devel zlib-devel perl-ExtUtils-MakeMaker
Loaded plugins: fastestmirror, langpacks
Loading mirror speeds from cached hostfile

＜なんかめっちゃ出る＞


Dependency Updated:
  e2fsprogs.x86_64 0:1.42.9-12.el7_5   e2fsprogs-libs.x86_64 0:1.42.9-12.el7_5 
  libcom_err.x86_64 0:1.42.9-12.el7_5  libss.x86_64 0:1.42.9-12.el7_5          

Complete!

[root@sheratan ~]#  wget https://www.kernel.org/pub/software/scm/git/git-＜最新バージョン。ここでは2.9.5＞.tar.gz
＜これでtar.gzファイルが落ちてきた＞
[root@sheratan ~]# mkdir temp
[root@sheratan ~]# cd temp/　←　大きな意味はない。～でやると、ファイルが残っていやかなと思った

[root@sheratan temp]# mv ../git-2.9.5.tar.gz ./
[root@sheratan temp]# tar zxvf git-2.9.5.tar.gz　←　ファイルを解凍
[root@sheratan temp]# ls
git-2.9.5  git-2.9.5.tar.gz

[root@sheratan temp]# cd git-2.9.5/
[root@sheratan git-2.9.5]#  make prefix=/usr/local all
    CC credential-store.o
/bin/sh: cc: command not found
make: *** [credential-store.o] Error 127  ←　なんかエラーがでる。gccが入っていないっぽい

[root@sheratan git-2.9.5]# yum install gcc　←　gccをインストール
Loaded plugins: fastestmirror, langpacks
Loading mirror speeds from cached hostfile
 * base: ftp.riken.jp
＜またいっぱい出る＞
Dependency Updated:
  libgcc.x86_64 0:4.8.5-28.el7_5.1       libgomp.x86_64 0:4.8.5-28.el7_5.1      

Complete!

[root@sheratan git-2.9.5]#  make prefix=/usr/local all　←　今度は大丈夫っぽい
    CC credential-store.o
    * new link flags

[root@sheratan git-2.9.5]# yum remove git　←　誤って入れてしまったバージョン低いのを消す

root@sheratan git-2.9.5]#  make prefix=/usr/local install
    SUBDIR perl
/usr/bin/perl Makefile.PL PREFIX='/usr/local' INSTALL_BASE='' --localedir='/usr/local/share/locale'
＜またいっぱいでる＞
done && \
./check_bindir "z$bindir" "z$execdir" "$bindir/git-add"

別ターミナルを立ち上げると、
[root@sheratan git-2.9.5]# git --version
git version 2.9.5
```
完成ですな






ここから先の方法で入れると、古いバージョンが入ってしまうので注意

```
[root@sheratan ~]# yum -y install git
Loaded plugins: fastestmirror, langpacks
Determining fastest mirrors
epel/x86_64/metalink                                     | 5.7 kB     00:00     
 * base: ftp.riken.jp

＜なんかいっぱい出る＞

Dependency Installed:
  perl-Error.noarch 1:0.17020-2.el7        perl-Git.noarch 0:1.8.3.1-14.el7_5   
  perl-TermReadKey.x86_64 0:2.30-20.el7   

Complete!
[root@sheratan ~]# git --version
git version 1.8.3.1　←最新版に対してかなり古い

```
