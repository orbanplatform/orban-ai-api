# Orban AI - 電商 AI 客服外掛整合教學

## 目錄

1. [概述](#1-概述)
2. [架構說明](#2-架構說明)
3. [事前準備](#3-事前準備)
4. [Step 1：取得 Orban AI 認證資訊](#step-1取得-orban-ai-認證資訊)
5. [Step 2：設定 App 伺服器](#step-2設定-app-伺服器)
6. [Step 3：啟動伺服器](#step-3啟動伺服器)
7. [Step 4：使用 HTTPS 隧道對外服務](#step-4使用-https-隧道對外服務)
8. [Step 5：部署到雲端（正式上線）](#step-5部署到雲端正式上線)
9. [API 規格](#api-規格)
10. [常見問題](#常見問題)

---

## 1. 概述

本教學說明如何將 **Orban AI** 的模型推論 API 整合為電商網站的 AI 智慧客服外掛。商家只需設定 **API Endpoint** 和 **金鑰**，即可在後台管理 AI 客服、測試對話。

---

## 2. 架構說明

```
┌──────────────────────────────┐
│        商家後台 / 前端頁面     │
│   (iframe 或獨立網頁載入)      │
│                               │
│   ┌───────────────────────┐  │
│   │    Orban AI 管理介面    │  │
│   │  - AI 對話測試          │  │
│   │  - 系統提示詞設定       │  │
│   │  - 模型參數調整         │  │
│   └───────────┬───────────┘  │
│               │               │
└───────────────┼───────────────┘
                │ POST /api/predict
                ▼
      ┌──────────────────┐
      │   App Server      │
      │  (Node.js:3000)   │
      │  API Proxy 轉發   │
      └────────┬─────────┘
               │ POST /v1/deployments/{id}/predict
               │ Authorization: Bearer <JWT_TOKEN>
               ▼
      ┌──────────────────┐
      │   Orban AI API    │
      │  (模型推論服務)    │
      └──────────────────┘
```

### 為什麼需要 App Server？

前端（瀏覽器）直接呼叫 Orban AI API 會被 **CORS 政策** 阻擋。透過 App Server 做 Proxy 轉發：
- 繞過 CORS 限制
- 金鑰不暴露在前端程式碼中
- 可擴充紀錄、限流等功能

---

## 3. 事前準備

| 項目 | 說明 |
|------|------|
| **Node.js** | v16 以上，[下載連結](https://nodejs.org/) |
| **Orban AI 帳號** | 取得 JWT Token 和 Deployment ID |

### 確認 Node.js 已安裝

```bash
node -v
# 應該顯示 v16.x 或以上
```

---

## Step 1：取得 Orban AI 認證資訊

登入 Orban AI 平台，取得以下兩項資訊：

| 項目 | 說明 | 範例 |
|------|------|------|
| **API Endpoint** | 模型推論 API 的位址 | `http://your-api-host:18080` |
| **JWT Token** | 身份認證金鑰 | `eyJhbGciOiJIUzI1NiIs...` |
| **Deployment ID** | 部署的模型 ID | `dp-xxxxxxxxxxxxxxxx` |

---

## Step 2：設定 App 伺服器

### 2.1 建立專案

```bash
mkdir shopline-app
cd shopline-app
```

### 2.2 設定認證資訊

打開 `server.js`，修改最上方的三個設定值：

```javascript
// ★ 修改為你自己的 Orban AI 認證資訊 ★
const ORBAN_API  = 'http://your-api-host:18080';        // API Endpoint
const DEPLOY_ID  = 'dp-xxxxxxxxxxxxxxxx';                // Deployment ID
const JWT_TOKEN  = 'eyJhbGciOiJIUzI1NiIs...';           // JWT Token
```

其他程式碼不需要修改。

---

## Step 3：啟動伺服器

```bash
node server.js
```

看到以下訊息表示成功：

```
Orban AI Shopline App server running at http://localhost:3000
```

### 驗證

```bash
# 健康檢查
curl http://localhost:3000/health
# 回傳: {"status":"ok"}

# 測試 AI 對話 (透過 Proxy)
curl -X POST http://localhost:3000/api/predict \
  -H "Content-Type: application/json" \
  -d '{"input":[{"role":"user","content":"你好"}],"config":{"temperature":0.7,"max_new_tokens":512}}'
```

也可以直接用瀏覽器打開 `http://localhost:3000` 查看管理介面。

---

## Step 4：使用 HTTPS 隧道對外服務

如果需要讓外部存取（如嵌入到電商平台），可用 Cloudflare Tunnel（免費、不需註冊）：

```bash
# 開啟新的終端機視窗
npx cloudflared tunnel --url http://localhost:3000
```

等待幾秒後會產生 HTTPS 網址：

```
https://xxxx-yyyy-zzzz.trycloudflare.com
```

此網址可直接提供給電商平台作為 App URL。

> **注意**：免費版每次重啟會產生新網址。正式上線請部署到雲端。

---

## Step 5：部署到雲端（正式上線）

開發測試完成後，將 App Server 部署到雲端伺服器：

1. 選擇雲端平台（AWS / GCP / Azure / 自有主機）
2. 上傳 `server.js`
3. 設定固定域名 + SSL 憑證
4. 啟動服務：`node server.js`
5. 將域名提供給電商平台

---

## API 規格

### Predict API

**Endpoint**

```
POST {ORBAN_API}/v1/deployments/{DEPLOYMENT_ID}/predict
```

**Headers**

```
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```

**Request Body**

```json
{
  "input": [
    { "role": "system", "content": "你是一位專業的電商客服..." },
    { "role": "user", "content": "請問這個商品有現貨嗎？" }
  ],
  "config": {
    "temperature": 0.7,
    "max_new_tokens": 512
  }
}
```

**Response Body**

```json
{
  "ret": 0,
  "data": {
    "output": "您好！感謝您的詢問，這款商品目前有現貨...",
    "latency_ms": 1234,
    "usage": {
      "prompt_tokens": 45,
      "completion_tokens": 67,
      "total_tokens": 112
    }
  }
}
```

**input 角色說明**

| role | 說明 |
|------|------|
| `system` | 系統提示詞，定義 AI 的角色和行為（選填） |
| `user` | 使用者的訊息 |
| `assistant` | AI 的歷史回覆（多輪對話時使用） |

**config 參數說明**

| 參數 | 類型 | 範圍 | 說明 |
|------|------|------|------|
| `temperature` | float | 0 ~ 2 | 越高越有創意，越低越精確 |
| `max_new_tokens` | int | 64 ~ 2048 | AI 回覆的最大 Token 數 |

---

## 專案結構

```
shopline-app/
├── README.md      # 本教學文件
└── server.js      # App 伺服器（含前端管理介面 + API Proxy）
```

### server.js 路由

| 路由 | 方法 | 說明 |
|------|------|------|
| `/` | GET | App 管理介面頁面 |
| `/api/predict` | POST | Proxy 端點，轉發請求到 Orban AI API |
| `/auth/callback` | GET | OAuth 回調處理 |
| `/health` | GET | 健康檢查 |

---

## 常見問題

### Q1: 聊天回覆「Failed to fetch」

CORS 問題。確認前端是打 `/api/predict`（經過 Proxy），不是直接打 Orban AI API。

### Q2: 聊天回覆「No response」

可能原因：
- Orban AI API 伺服器無法從外部存取
- JWT Token 過期
- Deployment ID 不正確

用以下指令檢查 API 是否正常：

```bash
curl -X POST http://localhost:3000/api/predict \
  -H "Content-Type: application/json" \
  -d '{"input":[{"role":"user","content":"你好"}],"config":{"temperature":0.7,"max_new_tokens":512}}'
```

### Q3: Cloudflare Tunnel 網址每次不同？

免費版限制。正式上線請部署到雲端伺服器並綁定固定域名。

### Q4: 如何保護 JWT Token？

目前 Token 寫在 `server.js` 中，只存在於伺服器端，不會暴露給前端。正式環境建議改用環境變數：

```bash
export ORBAN_JWT_TOKEN="eyJhbGciOiJIUzI1NiIs..."
```

```javascript
const JWT_TOKEN = process.env.ORBAN_JWT_TOKEN;
```
