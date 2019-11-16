# Install crostini

- 普通に設定からインストール
    - Neovim使いたかったんで、Debian 9だとPython周りが色々面倒でUbuntu18.04使いたかった
    - 下のを参考にLXDコンテナ入れ替えてUbuntuとかやってみたけど、パッケージの依存関係(OpenGL ES周り)が幾つか壊れててやっぱり止めた。
        - chromeos-cookbooks: [Container manipulation](https://chromeos-cookbooks.firebaseapp.com/setup.html#container-manipulations)
            - https://chromeos-cookbooks.firebaseapp.com/setup.html#container-manipulations
- ここでつまずく事はないはず。
- 念の為更新
```sh
$ sudo apt update && sudo apt -y upgrade
```

# Terminal

## Terminal app

- crostini備え付けのやつ
    - コレ
    ![terminal app](images/terminal_icon.png)

- 初期設定だと`Alt+?`のショートカットが効かないので、下記を参考に設定する。
    - [enable-shortcuts](https://www.reddit.com/r/Crostini/wiki/howto/enable-shortcuts)
- さらにDaruさんのTipsのおかげで日本語入力も可能に！
- 設定内容 (`Ctrl+Shift+P` -> `Keyboard bindings/shortcuts`)
```js
{
  "Alt-187": "PASS",
  "Alt-189": "PASS",
  "Alt-219": "PASS",
  "Alt-221": "PASS",
  "Ctrl-Shift-W": "PASS",
  "Ctrl-Space": "PASS"
}
```

## xfce4-terminal

- 背景透明化を使いたいのとFontはRicty使いたいので、`xfce4-terminal`とフォントを入れる。
```sh
$ sudo apt install xfce4-terminal fonts-ricty-diminished
```

- フォントとか、パレットはお好み設定すればOK
- 背景透明化だけ、ちょっとバグっててwork around

- 透明化
    - 普通に設定しようとこうなって、透過率50%固定になる。
    ![settings transparent fail](images/xfce4-terminal_transparent_fail.png)
    - んでimage設定に変更したら、何故か透過率設定できた。
    ![settings transparent success](images/xfce4-terminal_transparent_success.png)

# 日本語入力

- 基本的には`fcitx-mozc`なんだけど、`xfce4-terminal`で使うと一文字目で確定されるバグがあるので、そのへん含めて設定

## Install

- package install
```sh
$ sudo apt intall fcitx-mozc
```

- 環境変数の設定
    - 設定ファイルをローカルへコピー
    ```sh
    $ mkdir -p ~/.config/systemd/user
    $ cp -r /etc/systemd/user/cros-garcon.service.d ~/.config/systemd/user
    ```

    - 下記のように環境変数を設定する
    ```sh
    $ cd ~/.config/systemd/user/cros-garcon.service.d
    $ diff -u /etc/systemd/user/cros-garcon.service.d/cros-garcon-override.conf cros-garcon-override.conf
    ```
    ```diff
    --- /etc/systemd/user/cros-garcon.service.d/cros-garcon-override.conf   2019-11-04 19:40:32.723782239 +0900
    +++ cros-garcon-override.conf   2019-11-04 19:46:08.520804600 +0900
    @@ -6,3 +6,6 @@
     Environment="QT_QPA_PLATFORMTHEME=gtk2"
     Environment="XDG_CONFIG_HOME=%h/.config"
     Environment="XCURSOR_THEME=Adwaita"
    +Environment="GTK_IM_MODULE=fcitx"
    +Environment="QT_IM_MODULE=fcitx"
    +Environment="XMODIFIERS=@im=fcitx"
    ```

- 再起動後に`xfce4-terminal`上で下記を実行してちゃんと`Ctrl+Space`で日本語入力できればOK
```sh
$ fcitx-autostart
```
- 毎回自動起動するように設定する
```sh
$ echo '/usr/bin/fcitx-autostart' >> ~/.sommelierrc
```

## xfce4-terminal上での不具合

- 前述の日本語入力環境でも`xfce4-terminal`上で使うと、一文字目で確定されてしまうバグ？があるのでwork around入れる
    - 元のランチャーをローカルにコピー
    ```sh
    $ mkdir -p ~/.local/share/applications/
    $ cp /usr/share/applications/xfce4-terminal.desktop 
    ```

    - たぶんWaylandにWindowが飛んでるのが駄目なので、X11に飛ばすようにする
    ```sh
    $ cd ~/.local/share/applications
    $ diff -u /usr/share/applications/xfce4-terminal.desktop xfce4-terminal.desktop
    ```
    ```diff
    --- /usr/share/applications/xfce4-terminal.desktop      2019-11-04 20:17:14.711394145 +0900
    +++ xfce4-terminal.desktop      2019-11-04 20:11:23.293394145 +0900
    @@ -157,7 +157,8 @@
     GenericName[vi]=Trình giả lập Terminal
     GenericName[zh_CN]=终端模拟器
     GenericName[zh_TW]=終端機程式
    -Exec=xfce4-terminal
    +#Exec=xfce4-terminal
    +Exec=sommelier -X --scale=0.8 --accelerators="Super_L,<Alt>Bracketright,<Alt>Bracketleft,<Alt>Equal" /bin/sh -c "DISPLAY=:1 xfce4-terminal"
     Icon=utilities-terminal
     Terminal=false
     Type=Application
    ```

    - ちなみに`DISPLAY`番号によって使いみちが違う
        - `:0`: 通常
        - `:1`: LOW_DENSITY
            - 多分軽いけど、スケールが合わなくなるので`--scale=0.5`で辻褄合わせる
        - この辺読むともう少し細かく設定できる？
            - reddit: [Adjusting Display Scaling Per Application](https://www.reddit.com/r/Crostini/wiki/howto/adjust-display-scaling)
                - https://www.reddit.com/r/Crostini/wiki/howto/adjust-display-scaling
            - chromum: [sommelier](https://chromium.googlesource.com/chromiumos/platform2/+/master/vm_tools/sommelier/)
                - https://chromium.googlesource.com/chromiumos/platform2/+/master/vm_tools/sommelier/
        - ~~Electron使ってるアプリなんかはLOW_DENSITY使うと、それなりに使えるレスポンスになる~~
            - なんかChrome78になって通常の`DISPLAYのほうが軽くなった気がする。
