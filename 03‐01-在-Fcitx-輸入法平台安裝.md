在 Ubuntu / LinuxMing / DeepIn / ArchLinux... 作業系統的 Fcitx(小企鵝) 輸入法平台安裝【中州韻】輸入法。

## (1) 下載 rime-tlpa 輸入法


```
mkdir ~/tmp && cd $_
git clone https://github.com/AlanJui/rime-tlpa.git
cd rime-tlpa
```

## (2) 安裝輸入法

將 rime-tlpa 使用的輸入法設定檔，安裝到 Fcitx 輸入法平台的預設目錄路徑： `/usr/share/rime-data/default.yaml` 。

```
sudo cp *.yaml /usr/share/rime-data 
```

## (3) 在 RIME 輸入

最好將之改為使用者層級的個人化設定： ~/.config/ibus/rime/default.yaml 。

將 RIME 預設之設定檔（default.yaml），自作業系統層級的預設目錄中，複製到
使用者層級的預設目錄路徑中：~/.config/ibus/rime/ 。

```
cd ~/.config/ibus/rime
cp /usr/share/rime-data/default.yaml .
```
