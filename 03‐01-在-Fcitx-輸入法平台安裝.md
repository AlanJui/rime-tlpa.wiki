# 在 Kubuntu 26.04 作業系統，安裝 Fcitx5-RIME 輸入法。

在 Kubuntu 的 Plasma（Wayland）安裝輸入法框架，須使用 Fcitx 5 ，以它為中文輸入法，不要安裝舊版的 Fcitx 4。

## （1）安裝 Fcitx 5 輸入框架及 Fcitx5-RIME 輸入法

以下之操作，會在作業系統安裝 Fcitx 5 輸入框線服務及 Fcitx5-RIME 新酷音輸入法。

```
sudo apt update
sudo apt install fcitx5 fcitx5-rime fcitx5-chewing fcitx5-table-extra fcitx5-config-qt kde-config-fcitx5 im-config -y
im-config -n fcitx5
```

## （2）啟用 Fcitx 5

先【登出】作業系統，再【登入】，以便啟動 Fcitx 5 輸入框架服務。

1. 開啟 系統設定 → 鍵盤 → 虛擬鍵盤，選 Fcitx 5，按右下角之【套用】。

<img width="800" alt="螢幕截圖_20260927_141539" src="https://github.com/user-attachments/assets/9a86bf3d-8abf-4458-906f-6a7eadb3e8d5" />

2. 驗證 Fcitx 5 輸入框架服務已被啟用，且【中州韻】（RIME）輸入法也已可用。

進入【系統設定】/【輸入法】設定畫面，查核【輸入法開啟】框內，確認有【中州韻】項目已顯示。

<img width="800" alt="螢幕截圖_20260927_143251-1" src="https://github.com/user-attachments/assets/66196908-2164-44b9-bb74-953dd5f02b1b" />

3. 上述操作若是未見【中州韻】項目，則需使用**右下角**的`【新增輸入法...】`指令，自行手動加入。

<img width="800" alt="螢幕截圖_20260927_222422" src="https://github.com/user-attachments/assets/179fbf4d-ba10-46ef-9056-154c50cca2f6" />

<img width="800" alt="螢幕截圖_20260927_222610" src="https://github.com/user-attachments/assets/3d8f31c5-1892-49d5-8b7e-8c4da9970308" />

4. 驗證安裝結果。

按 `Ctrl+空白鍵` ，使用【輸入法切換鍵】進入【中州韻】輸入法。

<img width="800" alt="螢幕截圖_20260927_221102" src="https://github.com/user-attachments/assets/103b8b82-7ef9-4c2d-9a2f-922bf21db0fc" />

## （3）安裝 rime-tlpa 輸入方案

### 3.1 下載 rime-tlpa 輸入方案套件包

```bash
# 建置及進入工作目錄
mkdir ~/tmp && cd $_
# 下載輸入方案套件包
wget https://github.com/AlanJui/rime-tlpa/releases/download/v0.2.0/rime-tlpa-all-v0.2.0.zip
```
<img width="800" alt="image" src="https://github.com/user-attachments/assets/f3762c98-18a7-4b57-8e7b-86695ff9a9f9" />

### 3.2 安裝輸入法

將【**輸入方案套件包**】之各檔案，複製到 Fcitx-RIME 的【**設定配置目錄**】： `~/.local/share/fcitx5/rime` 。

```
# 將套件包解壓縮
unzip rime-tlpa-all-v0.2.0.zip
# 將套件包內含檔案，置入 iBus RIME 設定配置目錄
mv lua/ *.lua *.yaml ~/.local/share/fcitx5/rime
mv config/default.custom.yaml ~/.local/share/fcitx5/rime
```

### 3.3 部署 RIME

輸入方案套件包的檔案已置入【設定配置目錄】之後，尚需執行 RIME 之【**部署**】指令， rime-tlpa 輸入方案方能正式啟用。

1. 切換到 RIME 。

<img width="800" alt="螢幕截圖_20260927_210148" src="https://github.com/user-attachments/assets/c27801e5-c955-45b1-8dca-aff66e92b903" />

2. 部署 RIME 。

<img width="800" alt="螢幕截圖_20260927_210304" src="https://github.com/user-attachments/assets/e87314a1-7dad-4d41-b426-469d8c649fae" />

3. 驗證結果。

按下【**F4**】按鍵，若顯示【**方案選單**】，並能看見 rime-tlpa 之輸入方案名稱，則可證實安裝過程無誤，且 rime-tlpa 輸入方案已能開始使用。此時可再按【向下】或【向上】游標移動鍵，選用一個輸入方案，如：`十八音【方音符號】`，最後按下【Enter】鍵，決定選用此輸入方案。

<img width="800" alt="螢幕截圖_20260927_210532" src="https://github.com/user-attachments/assets/0190391c-9a52-4a56-b1df-1b6482f8279d" />
