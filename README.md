# AimSync AI 安裝檔發布

這個儲存庫只用來發布 **AimSync AI** 的 Windows 安裝檔與版本資訊，不包含程式原始碼。

- 下載：請到右側 **Releases**，或從官方網站的下載頁進入。
- 版本資訊：`latest.json`（官方網站與 AimSync AI 程式都讀取這個檔案檢查新版本）。
- 更新紀錄：`CHANGELOG.md`。

## 確認檔案完整

下載後在 PowerShell 執行，並與發布頁上的 SHA-256 比對：

```powershell
Get-FileHash .\AimSync-AI_版本_x64-setup.exe -Algorithm SHA256
```

## 數位簽章

安裝檔目前沒有程式碼簽章憑證，Windows 可能顯示「Windows 已保護您的電腦」。請先確認 SHA-256 一致，再點「其他資訊」→「仍要執行」。

## 聲明

AimSync AI 是獨立的第三方工具，並非 Riot Games 官方產品，未經 Riot Games 背書或贊助。VALORANT 與 Riot Games 為 Riot Games, Inc. 的商標或註冊商標。
