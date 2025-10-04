熟悉使用：端機機、編輯器之使用者，適合以此方式進行安裝作業。

1. 下載【輸入法發行套件】。
![alt](https://github.com/AlanJui/rime-tlpa/raw/main/docs/static/img/github_release.png)


![發行套件包](https://github.com/AlanJui/rime-tlpa/raw/main/docs/static/img/github_release.png)

   1. rime-tlpa-all-v0.1.zip: 專案産出之所有輸入法
   2. rime-tlpa-bp-v0.1.zip: 漢字庫採【閩拼方案】拼音系統之輸入法
   3. rime-tlpa-tlpa-v0.1.zip: 漢字庫採【台語拼音】拼音系統之輸入法
   4. rime-tlpa-zu2-v0.1.zip: 漢字庫採【台語注音二式】拼音系統之輸入法

![輸入法建構項目配置表](https://github.com/AlanJui/rime-tlpa/raw/main/docs/static/img/%E8%BC%B8%E5%85%A5%E6%B3%95%E5%BB%BA%E6%A7%8B%E9%A0%85%E7%9B%AE%E9%85%8D%E7%BD%AE%E8%A1%A8.png)


2. 將【輸入法發行套件】ZIP 解壓縮。
<img  alt="2025-10-04_14-23-21" src="https://github.com/user-attachments/assets/e8df384f-7489-4af0-beae-217fc1dd57f7" />

3. 將本專案産出之輸入方案複製到【小狼毫輸入法輸入方案設定目錄】

```PowerShell
PS C:\Users\AlanJui> cp C:\Users\AlanJui\Downloads\rime-tlpa-all-v0.1\*.yaml C:\Users\《使用者登入帳號》\AppData\Roaming\Rime  
```

<img  alt="2025-10-04_14-35-05" src="https://github.com/user-attachments/assets/9c62da7d-9b49-439b-a196-aaf99e8aabe2" />

4. 使用文字編輯器，進行安裝設定，並於完成後存檔。

```PowerShell
PS C:\Users\AlanJui> nvim C:\Users\《使用者登入帳號》\AppData\Roaming\Rime\default.custom.yaml
```

**【輸入方案檔案與schema_id對照表】：**

<img alt="2025-10-04_15-15-06" src="https://github.com/user-attachments/assets/e04914f4-a7ef-43c5-a7d4-aa93f7b41b19" />

**【完成設定結果】：**

<img  alt="2025-10-04_14-44-10" src="https://github.com/user-attachments/assets/b6382127-ab01-4ce3-8ea3-3689e9ad256e" />

5. 透過【重新部署】指令，重新啟動【小狼毫輸入法】。

<img alt="2025-10-04_14-51-21" src="https://github.com/user-attachments/assets/b20e640d-8e9e-42d9-aa8b-dd9fa30a1966" />



