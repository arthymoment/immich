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

# Vaultwarden 管理員登入金鑰 (Token)
# 請使用 `docker exec -it vaultwarden vaultwarden hash` 指令產生
ADMIN_TOKEN='<YOUR_HASHED_ADMIN_TOKEN>'

# --- WebSocket 設定 ---
# 啟用 WebSocket 通知，讓各裝置間的同步更即時
WEBSOCKET_ENABLED=true
```

---

## 部署與指令流程

以下指令請在 PowerShell 或 CMD 中執行。

1.  **準備工作**
    -   在本地電腦建立專案目錄，例如 `C:\docker\vaultwarden`。
    -   將 `docker-compose.yml` 和 `.env` 檔案放入此目錄。
    -   根據您的需求修改 `.env` 檔案。

2.  **切換到專案目錄**
    ```powershell
    cd C:\docker\vaultwarden
    ```

3.  **首次啟動服務**
    此指令會在背景啟動服務，並自動下載所需的映像檔。
    ```powershell
    docker compose up -d
    ```

4.  **產生安全的管理員密碼**
    服務啟動後，執行此指令來為您的管理員密碼產生一個安全的雜湊值。
    ```powershell
    docker exec -it vaultwarden vaultwarden hash
    ```
    -   根據提示，連續輸入兩次您想設定的密碼。
    -   複製整行以 `$argon2id$` 開頭的輸出結果。
    -   用文字編輯器打開 `.env` 檔案，將 `ADMIN_TOKEN` 的值替換為剛剛複製的雜湊值。

5.  **套用新設定並重啟**
    為了讓更新後的 `.env` 檔案生效，再次執行 `up` 指令。Docker 會偵測到設定變更並重新建立容器。
    ```powershell
    docker compose up -d
    ```
    部署完成！

## 主要操作指令 (在專案目錄下執行)

-   **啟動或重啟服務**:
    ```powershell
    # 在背景啟動服務，若有設定變更會自動套用
    docker compose up -d
    ```

-   **停止服務**:
    ```powershell
    # 停止並移除容器，但資料卷(volume)中的資料會被保留，是安全的關閉方式
    docker compose down
    ```

-   **檢查容器運行狀態**:
    ```powershell
    # 列出目前專案的容器運行狀態
    docker compose ps
    ```
    ```powershell
    # 列出所有在 Docker 中運行的容器
    docker ps
    ```

-   **查看服務日誌**:
    ```powershell
    # 即時查看 Vaultwarden 服務的輸出日誌，對於除錯很有幫助
    docker compose logs -f
    ```

-   **更新服務版本**:
    ```powershell
    # 步驟一：拉取最新的 vaultwarden/server 映像檔
    docker compose pull

    # 步驟二：用最新的映像檔重新啟動服務
    docker compose up -d
    ```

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

## 備份策略

-   **核心資料**: Vaultwarden 的所有資料 (使用者、密碼、設定) 都存放在名為 `vaultwarden-data` 的 Docker volume 中。
-   **備份方法**: 定期備份 Docker volume 的實體路徑 (`C:\ProgramData\docker\volumes\vaultwarden_vaultwarden-data\_data`) 到您的 NAS 或其他安全的位置。