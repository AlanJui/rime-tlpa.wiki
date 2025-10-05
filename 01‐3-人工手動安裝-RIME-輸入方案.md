對於熟悉電腦技術，懂得如何操作使用：端機機、編輯器之使用者，適合以此方式進行安裝作業。

1. 事前準備。

  - 已下載[【輸入法發行套件】](https://github.com/AlanJui/rime-tlpa/releases)。
  - 輸入法套件包已解壓縮，並複製到【小狼毫輸入方案設定目錄】。

2. 使用文字編輯器，編輯【小狼毫輸入方案設定檔】，並於完成後存檔。

   【小狼毫輸入方案設定檔】路徑：C:\\Users\\`《使用者登入帳號》`\\AppData\Roaming\Rime\default.custom.yaml

```PowerShell
PS C:\Users\AlanJui> nvim C:\Users\《使用者登入帳號》\AppData\Roaming\Rime\default.custom.yaml
```

**【完成設定結果】：**

```Bash
customization:
  distribution_code_name: Weasel
  distribution_version: 0.17.4
  generator: "Rime::SwitcherSettings"
  modified_time: "Sat Oct  4 20:15:06 2025"
  rime_version: 1.13.1
patch:
  "log/level": info
  schema_list:
    #------------------------------------------------------------------------
    # 注音符號鍵盤練習
    #------------------------------------------------------------------------
    - { schema: kb_hong_im } # 方音按鍵練習
    #------------------------------------------------------------------------
    # 台語拼音（TLPA）輸入法
    #------------------------------------------------------------------------
    - { schema: tlpa_phing_im } # 拼音輸入法，台語拼音（TLPA）
    - { schema: tlpa_hong_im }  # 注音輸入法，台語拼音（TLPA）
    #------------------------------------------------------------------------
    # 吳守禮方音符號與注音二式輸入法
    #------------------------------------------------------------------------
    - { schema: zu_im_2_phing_im } # 台語注音二式輸入法
    - { schema: zu_im_2_hong_im } # 台語注音二式輸入法
    #------------------------------------------------------------------------
    # 閩拼方案（BP）輸入法
    #------------------------------------------------------------------------
    - { schema: bp_phing_im } # 閩拼方案輸入法
    - { schema: bp_hong_im } # 閩拼方案輸入法
```

<img  alt="2025-10-04_14-44-10" src="https://github.com/user-attachments/assets/b6382127-ab01-4ce3-8ea3-3689e9ad256e" />

5. 透過【重新部署】指令，重新啟動【小狼毫輸入法】。

<img alt="2025-10-04_14-51-21" src="https://github.com/user-attachments/assets/b20e640d-8e9e-42d9-aa8b-dd9fa30a1966" />



