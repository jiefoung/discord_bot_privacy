# 隱私權政策 / Privacy Policy
**最後更新 / Last Updated:** 2025-09-06

本文件說明您在使用本 Discord 機器人（以下稱「本機器人」）時，資料如何被蒐集、使用、保存與分享。This document explains how data are collected, used, stored, and shared when you use this Discord bot (“the Bot”).

> ⚠️ 提醒 / Note:  
> 本機器人由伺服器管理者自架與維運，非 Discord 官方產品；除本文另有註明的第三方服務外，資料主要只在管理者的主機上處理與暫存。The Bot is self‑hosted by the server admins and is not an official Discord product. Except for the third‑party services listed below, data are processed/stored on the admin’s machine.

---

## 適用範圍 / Scope
- 本政策適用於您在任何伺服器、任何頻道與私訊中與本機器人的互動。  
  This Policy applies to your interactions with the Bot in any server, channel, or DM.

- 若伺服器或社群另有自訂規範，除非牴觸，亦同時適用。  
  Server‑specific policies may also apply where not in conflict.

---

## 我們蒐集與處理的資料 / Data We Collect & Process
依功能不同，本機器人可能會處理以下類型的資料（多數僅短暫記憶於記憶體或臨時檔）：  
Depending on features used, the Bot may process the following (mostly ephemeral) data:

1. **Discord 基本識別**：使用者 ID、使用者名稱/暱稱、伺服器 ID、頻道 ID、訊息/互動 ID。  
   **Basic Discord identifiers**: user IDs, usernames/nicknames, guild IDs, channel IDs, message/interaction IDs.

2. **指令與參數**：您輸入的斜線指令與其參數（如 `/play` 的連結、`/speak` 的文字、`/lottery` 的名額等）。  
   **Slash commands & parameters**: e.g., URLs for `/play`, text for `/speak`, counts for `/lottery`, etc.

3. **訊息內容**：為了觸發固定回覆（`on_message` 關鍵字對應），會比對您傳送的訊息內容。  
   **Message content**: used to match keyword‑based replies (`on_message` mapping).

4. **語音狀態與播放資訊**：僅為進出語音房與播放音訊（來源、標題、播放進度、錯誤日誌）之必要資訊；**不會錄製或上傳您的語音**。  
   **Voice state & playback**: joining voice channels and playing audio (source, title, offsets, error logs). **Your voice is neither recorded nor uploaded**.

5. **設定檔與持久化資料**：例如成員數顯示的頻道與訊息 ID 會儲存於 `data/membercount_config.json`。  
   **Configs & persistent data**: e.g., channel/message IDs for member‑count display in `data/membercount_config.json`.

6. **第三方 API 互動資料**：使用外部服務所必需的請求內容（例如天氣 API 的城市、memes API 取得圖片）。  
   **Third‑party API request data**: minimal data needed to call external services (e.g., city for weather, meme retrieval).

7. **暫存媒體與暫存檔**：為提供 `/play`、`/sing`、TTS/RVC 等功能，會於本機建立臨時檔並於流程結束後刪除。  
   **Temporary media/files**: created locally for `/play`, `/sing`, TTS/RVC and removed after use.

---

## 我們如何使用資料 / How We Use Data
- 提供核心功能：音樂播放（YouTube 來源）、TTS 語音播報、RVC 變聲、抽獎、天氣查詢、meme 轉貼、成員統計等。  
  Provide features: music playback (YouTube source), TTS announcements, RVC voice conversion, raffles, weather, memes, member stats, etc.

- 安全性與除錯：偵錯日誌與錯誤訊息僅用於維護與故障排除。  
  Security & debugging: logs/errors are used for maintenance and troubleshooting.

- 防止濫用：必要時依伺服器規則限制使用（例如權限不足時的拒絕回覆）。  
  Abuse prevention: enforce server rules/permissions.

---

## 第三方服務 / Third‑Party Services
部分功能會與下列服務互動（僅傳遞提供該功能所需之最小資料）：  
Some features interact with these services (only the minimum necessary data are sent):

- **Discord（Discord, Inc.）**：機器人與使用者互動、取得事件與傳送訊息。  
  **Discord**: interactions, events, and messages.

- **Microsoft Edge TTS / Azure Speech**：`/speak` 的文字會送至語音合成服務，回傳音訊在本地播放/處理。  
  **Microsoft Edge TTS / Azure Speech**: text from `/speak` is sent for synthesis; audio is processed/played locally.

- **YouTube（Google LLC）**：`/play` 與 `/sing` 可能抓取公開可存取的音訊串流或下載臨時音檔於本地處理。  
  **YouTube**: `/play` and `/sing` may fetch publicly accessible audio streams or temporarily download audio locally.

- **memes.tw**：取得隨機梗圖。  
  **memes.tw**: fetch random memes.

- **中央氣象署（CWA, Taiwan）**：查詢台中市（或指定地點）的天氣資料。  
  **CWA (Taiwan)**: weather info for Taichung or specified locations.

> **UVR/RVC 說明 / UVR & RVC Note**  
> UVR 分離與 RVC 變聲在**本地端**執行，不會上傳您的語音或人聲檔至雲端服務。  
> UVR separation and RVC conversion run **locally**; your voice/vocals are **not** uploaded to cloud services.

---

## 不做的事 / What We Do NOT Do
- 不販售、出租或用於行銷分析。  
  We do **not** sell, rent, or use data for marketing analytics.
- 不建立使用者個人化廣告或剖析。  
  We do **not** build advertising profiles or perform user profiling.
- 不錄音/上傳語音聊天內容。  
  We do **not** record or upload your voice chat audio.

---

## 法律依據 / Legal Bases
- 履行您提出的請求（例如您輸入指令時）。  
  Performance of your requests (when you invoke commands).
- 伺服器管理的正當利益（維護安全、除錯、濫用防治）。  
  Legitimate interests in server administration (security, debugging, abuse prevention).
- 取得同意之處（例如您主動輸入 `/speak` 文字供 TTS 使用）。  
  Consent where applicable (e.g., you submit `/speak` text for TTS).

---

## 保存與刪除 / Retention & Deletion
- **暫存檔**：TTS、YT 音檔、UVR/RVC 中間產物皆為臨時檔，流程結束即刪除。  
  **Temporary files**: TTS, YT audio, UVR/RVC artifacts are removed after processing.

- **設定檔**：如 `data/membercount_config.json` 會持續保存以提供功能，直至管理者清除或卸載。  
  **Configs**: e.g., `data/membercount_config.json` retained until removed by admins or uninstall.

- **日誌**：預設僅在主控台；若管理者啟用檔案日誌，保存期由管理者自訂。  
  **Logs**: console by default; if file logging is enabled, retention is admin‑defined.

您可向伺服器管理者請求刪除可識別資料（如設定檔中的訊息/頻道 ID）。  
You may request deletion of identifiable data (e.g., IDs in config files) from the server admins.

---

## 您的權利 / Your Rights
視適用法域（如 GDPR/CCPA），您可能享有：存取、更正、刪除、限制處理、資料可攜、反對處理、撤回同意等權利。  
Subject to your jurisdiction (e.g., GDPR/CCPA), you may have rights to access, rectify, delete, restrict, portability, object, and withdraw consent.

申請方式：請聯絡伺服器管理者或本機器人維運者（見本文「聯絡我們」）。  
How to exercise: contact the server admins or Bot operator (see “Contact Us”).

---

## 兒童資料 / Children’s Privacy
本機器人僅面向符合 Discord 服務條款年齡之使用者；我們不會有意識地蒐集 13 歲以下（或當地法定年齡）兒童的個資。  
The Bot targets users who meet Discord’s age requirements; we do not knowingly collect personal data from children under 13 (or the applicable age).

---

## 國際傳輸 / International Transfers
由於 Discord 與第三方服務的全球基礎設施，您的資料可能在境外處理。具體傳輸受它們各自的政策與法規約束。  
Because Discord and third‑party services operate globally, your data may be processed outside your country, subject to their policies and laws.

---

## 安全性 / Security
我們採用合理的技術與組織措施保護資料（最小權限、權杖保密、臨時檔自動清理）。然而，任何網路傳輸與系統皆無法保證絕對安全。  
We implement reasonable technical/organizational measures (least privilege, token secrecy, temp file cleanup). No method is 100% secure.

---

## 連結與第三方內容 / Links & Third‑Party Content
音樂/圖片連結與外部 API 內容由第三方提供，該內容受第三方條款與政策拘束。我們不對其內容或可用性負責。  
Links and API content are provided by third parties and subject to their terms/policies. We are not responsible for their content or availability.

---

## 變更本政策 / Changes to This Policy
我們可能因功能或法規調整而更新本政策；重大變更會於版本控制平台或伺服器公告。您持續使用視為接受更新後的條款。  
We may update this Policy for features or legal reasons; material changes will be announced via version control or server notices. Continued use constitutes acceptance.

---

## 聯絡我們 / Contact Us
- **Discord**：請私訊伺服器管理者或於伺服器提出工單/回報。  
  **Discord**: DM the server admins or open a ticket/report in the server.
- **Email**：`jamie.shu.0818@gmail.com`  
- **專案網址/ Project URL**：`https://hackmd.io/Fu__JaEuSvOJlTrbsWnYvg`

