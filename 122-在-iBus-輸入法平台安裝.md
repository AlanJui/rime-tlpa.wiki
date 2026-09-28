在 Ubuntu / LinuxMing / DeepIn / ArchLinux... 作業系統的 iBus 輸入法平台安裝【中州韻】輸入法。

## (1) 下載 rime-tlpa 輸入方案套件包

```bash
# 建置及進入工作目錄
mkdir ~/tmp && cd $_
# 下載輸入方案套件包
wget https://github.com/AlanJui/rime-tlpa/releases/download/v0.2.0/rime-tlpa-all-v0.2.0.zip
```
<img width="800" alt="image" src="https://github.com/user-attachments/assets/f3762c98-18a7-4b57-8e7b-86695ff9a9f9" />

## (2) 安裝輸入法

將【**輸入方案套件包**】內含檔案，複製到 iBus RIME 的【**設定配置目錄**】： `~/.config/ibus/rime` 。

```
# 將套件包解壓縮
unzip rime-tlpa-all-v0.2.0.zip
# 將套件包內含檔案，置入 iBus RIME 設定配置目錄
mv lua/ *.lua *.yaml ~/.config/ibus/rime
mv config/*.yaml ~/.config/ibus/rime
```

## (3) 部署 RIME

輸入方案套件包的檔案已置入【設定配置目錄】之後，尚需執行 RIME 之【**部署**】指令， rime-tlpa 輸入方案方能正式啟用。

1. 切換到 RIME 。

<img width="800" alt="螢幕快照 2026-09-27 12-29-46" src="https://github.com/user-attachments/assets/b75e730c-f783-4a30-9623-7af9afe10965" />

2. 部署 RIME 。

<img width="800" alt="螢幕快照 2026-09-27 12-31-49" src="https://github.com/user-attachments/assets/fef55059-de48-412c-babe-4854e58f7be1" />

3. 驗證結果。

按下【**F4**】按鍵，若顯示【**方案選單**】，並能看見 rime-tlpa 之輸入方案名稱，則可證實安裝過程無誤，且 rime-tlpa 輸入方案已能開始使用。

<img width="800" alt="螢幕快照 2026-09-27 12-42-39" src="https://github.com/user-attachments/assets/f3ad1883-9cd3-4903-9779-9138ac326765" />

