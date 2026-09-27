# 在 Kubuntu 26.04 作業系統，安裝 Fcitx5-RIME 輸入法。

在 Kubuntu 的 Plasma（Wayland）安裝輸入法框架，須使用 Fcitx 5 ，以它為中文輸入法，不要安裝舊版的 Fcitx 4。

## （1）安裝 Fcitx5-RIME

以下之操作，會在作業系統安裝 Fcitx 5 輸入框線服務及 Fcitx5-RIME 注音輸入法。

```
sudo apt update
sudo apt install fcitx5 fcitx5-chewing fcitx5-config-qt kde-config-fcitx5 im-config -y
# 另一種安裝方法
# sudo apt install fcitx5-rime kde-config-fcitx5 fcitx5-frontend-gtk3 fcitx5-frontend-gtk4
im-config -n fcitx5
```

## （2）啟用 Fcitx 5

先【登出】作業系統，再【登入】，以便啟動 Fcitx 5 輸入框架服務。

1. 開啟 系統設定 → 鍵盤 → 虛擬鍵盤，選 Fcitx 5，按右下角之【套用】。

<img width="800" alt="螢幕截圖_20260927_141539" src="https://github.com/user-attachments/assets/9a86bf3d-8abf-4458-906f-6a7eadb3e8d5" />

2. 驗證 Fcitx 5 輸入框架服務已被啟用，且【中州韻】（RIME）輸入法也已可用。

進入【系統設定】/【輸入法】設定畫面，查核【輸入法開啟】框內，確認有【中州韻】項目已顯示。

<img width="800" alt="螢幕截圖_20260927_143251-1" src="https://github.com/user-attachments/assets/66196908-2164-44b9-bb74-953dd5f02b1b" />

3. 驗證安裝結果。

按 `Ctrl+空白鍵` ，使用【輸入法切換鍵】進入【中州韻】輸入法。

<img width="800" alt="螢幕截圖_20260927_204656" src="https://github.com/user-attachments/assets/7a7b3237-d802-4e2a-9812-21e8e991b198" />








# 在 Ubuntu / LinuxMint / DeepIn / ArchLinux... 作業系統的 Fcitx(小企鵝) 輸入法平台安裝【中州韻】輸入法。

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

## (3) 啟用 rime-tlpa 輸入法

變更 RIME 輸入法平台的設定，以便啟用 rime-tlpa 輸入法。RIME 輸入法平台的設定檔，存放於目錄路徑： /usr/share/rime-data/default.yaml 。

```shell
sudo vim /usr/share/rime-data/default.yaml .
```

設定檔的變更結果如下：

```shell
# Rime default settings
# encoding: utf-8

config_version: '0.40'

schema_list:
   - {schema: tlpa_peh_ue}               # 河洛白話（使用TLPA拼音輸入）
    - {schema: tlpa_peh_ue_cu_im}       # 河洛白話注音（使用拼音輸入，顯示注音符號標讀音）
    - {schema: tlpa_peh_ue_hong_im}     # 河洛白話方音（使用拼音輸入，顯示方音符號標讀音）
    - {schema: tlpa_peh_ue_cap_peh_im}  # 河洛白話十八音（使用拼音輸入，顯示十八音標讀音）
    #------------------------------------
    - {schema: tlpa_cu_im}          # 河洛注音
    - {schema: tlpa_holok_piau_im}  # 河洛標音（用注音符號標注音）
    - {schema: tlpa_hong_im}        # 河洛方音
    #------------------------------------
    - {schema: tlpa_sip_ngoo_im}    # 河洛十五音（使用雅俗通十五音韻書）
    - {schema: tlpa_kong_un}        # 河洛廣韻
    - {schema: tlpa_hong_im_kb}     # 方音按鍵練習
    #------------------------------------

patch:
  "style/font_face": "Iansui 094, Noto Sans CJK TC"
  "style/font_point": 28
  "style/horizontal": false

switcher:
  ......
```

## (4) 重新啟動 RIME 平台

重新啟動 RIME 輸入法平台，以便 RIME 設定檔的變更能夠立即生效，以便啟用 rime-tlpa 輸入法。

![Restart Fcitx 5](https://github.com/AlanJui/rime-tlpa/blob/main/docs/static/img/Fcitx_Restart.png)
