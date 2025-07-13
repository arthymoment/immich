# 自架 Vaultwarden (Bitwarden) 服務部署紀錄

本專案紀錄了在 Windows 11 環境下，透過 Docker Compose 建立一個私有的 Vaultwarden 密碼管理伺服器的完整流程。

## 專案目標

-   在本地環境建立一個安全、獨立的密碼管理系統。
-   使用 Docker 進行容器化部署，方便管理與遷移。
-   透過 Synology NAS 的反向代理伺服器，實現 HTTPS 加密連線。
-   將可變參數分離至 `.env` 檔案，保護敏感資訊並方便日後修改。

## 系統環境

-   **作業系統**: Windows 11
-   **容器化平台**: Docker Desktop for Windows
-   **反向代理**: Synology NAS (DSM)
-   **時區**: Asia/Taipei

## 設定檔

專案包含兩個核心設定檔：

1.  `docker-compose.yml`: 定義服務、網路與資料卷。
2.  `.env`: 儲存所有環境變數與個人化參數。

---

### `docker-compose.yml`

```yaml
# docker-compose.yml
# Docker Compose 配置文件版本
version: '3.8'

services:
  # 服務名稱
  vaultwarden:
    # 使用最新的 vaultwarden/server 映像檔
    image: vaultwarden/server:latest
    # 設定容器名稱，方便管理
    container_name: vaultwarden
    # 設定容器總是自動重新啟動
    restart: always
    # 讀取 .env 檔案中的環境變數
    env_file: .env
    # 將本機的 8080 連接埠(port)對應到容器的 80 port
    ports:
      - "8080:80"
    # 設定資料儲存區，將容器內的 /data 目錄掛載到 Docker 的 volume
    volumes:
      - vaultwarden-data:/data/

# 定義 Docker volume，用於永久保存資料
volumes:
  vaultwarden-data:
    driver: local
```

---

### `.env` (範本)

**注意：** 請勿將含有真實密碼的 `.env` 檔案直接上傳到公開的 Git 儲存庫。

```ini
# .env - Vaultwarden 參數檔

# --- 基本設定 ---
# 時區設定
TZ=Asia/Taipei

# --- 網域與註冊設定 ---
# 您的服務網址，必須是 https 開頭
DOMAIN=https://<YOUR_DOMAIN_NAME>

# 是否允許新使用者註冊 (建議在初始設定完成後改為 false)
SIGNUPS_ALLOWED=false

# --- 管理員後台設定 ---
# 啟用管理員頁面 (/admin)
ADMIN_PAGE_ENABLED=true

# Vaultwarden 管理後台的登入金鑰 (Token)
# 請使用 `docker exec -it vaultwarden vaultwarden hash` 指令產生
ADMIN_TOKEN='<YOUR_HASHED_ADMIN_TOKEN>'

# --- WebSocket 設定 ---
# 啟用 WebSocket 通知，讓各裝置間的同步更即時
WEBSOCKET_ENABLED=true
```

## 部署流程

1.  **準備環境**: 在 Windows 11 上安裝 Docker Desktop。
2.  **建立目錄**: 建立一個資料夾，例如 `C:\docker\vaultwarden`。
3.  **建立設定檔**: 將上述 `docker-compose.yml` 和 `.env` 檔案放入該目錄。
4.  **修改參數**: 根據您的實際情況修改 `.env` 檔案中的 `<YOUR_DOMAIN_NAME>`。
5.  **啟動服務**: 開啟 PowerShell，進入該目錄，執行 `docker compose up -d`。
6.  **產生管理員密碼**:
    - 執行 `docker exec -it vaultwarden vaultwarden hash`。
    - 輸入您想設定的複雜密碼，並將產生的 Argon2 雜湊值複製。
    - 更新 `.env` 檔案中的 `ADMIN_TOKEN`。
7.  **重啟服務**: 再次執行 `docker compose up -d` 使新密碼生效。

## Synology 反向代理設定

1.  登入 DSM，前往 **控制台 > 登入入口 > 進階 > 反向代理伺服器**。
2.  **新增** 一條規則：
    -   **來源**:
        -   通訊協定: `HTTPS`
        -   主機名稱: `<YOUR_DOMAIN_NAME>` (例如: vaultwarden.arthymoment.dsmynas.org)
        -   連接埠: `443`
        -   勾選 `啟用 HSTS` 和 `啟用 HTTP/2`
    -   **目的地**:
        -   通訊協定: `HTTP`
        -   主機名稱: `[您 Windows 11 電腦的內網 IP 位址]`
        -   連接埠: `8080` (或您在 `docker-compose.yml` 中設定的 port)
    -   **自訂標頭**: 點擊 `建立` > `WebSocket`，自動加入所需設定。
3.  **憑證**: 確保您已在 **安全性 > 憑證** 中為該網域設定了有效的 SSL 憑證。

## 維護

-   **更新服務**: 定期在專案目錄執行 `docker compose pull` 拉取最新映像檔，然後執行 `docker compose up -d` 重新建立容器即可更新。
-   **備份**: 定期備份 Docker volume `vaultwarden-data` 的實體路徑，以保護您的密碼資料。