# GMI API文檔解決方案評估

## Overview

目前現有API文檔相對簡易，比對競爭對手的文檔明顯陽春許多，經調研多是採用 Mintlify 框架進行文檔撰寫，故以下進行相關調研與介紹，並且以 Gitbook 作為對照組一起評估功能以及後續維運成本。

## Mintlify
### Requirement
1. 至少連接一個公開的 Github / GitLab 儲存庫。
2. 若須invite members、Ask AI則需Pro級別 (250$/Month)

![ask ai](images/mintlify/ask-ai.png)
### 工作流程
![alt text](images/mintlify/web-editor.png)
#### Web Editor Visual Mode & Markdown Mode
1. Visual Mode可以直接插入UI元件  ![alt text](images/mintlify/visual-editing.png)
2. 其餘操作與編程用IDE雷同。同理，也可以本機編輯推送。
   
#### 部署相關
1. Undo Change
2. Publish
3. Visit Docs
 ![alt text](images/mintlify/publish.png)
#### 頁面編排
1. 透過`docs.json`編輯。
   ``` json
    "navigation": {
    "tabs": [
        {
        "tab": "Guides",
        "groups": [
            {
            "group": "Getting started",
            "pages": [
                "index",
                "quickstart",
                "development"
            ]
            },
            {
            "group": "AI tools",
            "pages": [
                "ai-tools/cursor",
                "ai-tools/claude-code",
                "ai-tools/windsurf"
            ]
            }
        ]
        },
        {
        "tab": "API reference",
        "groups": [
            {
            "group": "API documentation",
            "pages": [
                "api-reference/introduction"
            ]
            },
            {
            "group": "Endpoint examples",
            "pages": [
                "api-reference/endpoint/get",
                "api-reference/endpoint/create",
                "api-reference/endpoint/delete",
                "api-reference/endpoint/webhook"
            ]
            }
        ]
        }
    ],
    ``` 
2. swagger.json也需放置或者透過超連結引用。
   ![alt text](images/mintlify/swagger.png)
3. 文檔透過 Front Matter 的 `openai` 字段對應
      ![alt text](images/mintlify/apidoc.png)
4. 可支援[多個swagger檔](https://mintlify.com/docs/settings#param-openapi)


#### 體驗不良處
1. Web Editor沒有複製檔案功能、沒有Format功能
   1. 所以建議複雜操作使用本機IDE
2. Publish有Bug只能按一次


## GitBook

功能極度豐富，Mintlify沒有任何競爭機會；Mintlify 有的功能 Gitbook 都有且作得更成熟，更不用提額外還有很多 Mintlify 沒有的功能。
這邊不一一枚舉功能，有興趣者建議請Ken邀請直接上手體驗。

https://ken-test.gitbook.io/ken-test/

## 技術方案比較

| 比較項目          | Mintlify                                                               | GitBook                                                              |
| ----------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **官方網站**      | https://mintlify.com                                                   | https://www.gitbook.com/solutions/api                                |
| **技術框架**      | 自建框架                                                               | 自建平台                                                             |
| **SDK展示**       | ✅ 自動生成SDK展示頁面                                                  | ✅ 自動生成SDK展示頁面  置                                                     |
| **多語言支援**    | ❌ 需建立多個site                                                       | ✅ 內建多語言資源                                                     |
| **UI/UX設計**     | ✅ 美觀的現代化設計                                                     | ✅ 成熟穩定的設計                                                     |
| **Git整合**       | ✅ GitHub/GitLab整合，自動部署                                          | ✅ 版本控制功能                                                       |
| **協作編輯**      | ❌ 功能有限                                                             | ✅ 成熟的協作平台                                                     |
| **Review功能**    | ❌ 無Request Change功能                                                 | ✅ 支援Request Change、整合Change流程                                |
| **版本控制**      | ✅ Git整合，自動部署                                                     | ✅ 內建版本控制、分支管理                                             |
| **技術門檻**      | ✅ 熟悉Markdown/前端者易上手                                             | ❌ 功能複雜，介面繁多，問題排除困難                                   |
| **儲存庫控制**    | ✅ 完全透過Git儲存庫控制                                                 | ❌ 部分功能需透過Site設定，無法完全透過儲存庫控制                     |
| **自定義程度**    | ❌ 有限                                                                 | ✅ 較高                                                               |
| **功能豐富度**    | ❌ 功能相對簡單                                                         | ✅ **功能遠遠更豐富**                                                 |
| **Git儲存庫需求** | ❌ **必須使用Git儲存庫**                                                | ✅ 可選                                                               |
| **整合功能**      | ❌ 整合選項有限                                                         | ✅ **整合功能數量遠遠更多**                                           |
| **身份驗證**      | 需Content Sales方案                                                  | 需Ultimate級別                                                     |
| **Doc Agent**     | ❌ 無AI自動優化功能                                                     | ✅ AI自動根據用戶對話反饋優化文檔                                   |
| **主題選擇**      | ❌ 主題選項有限                                                         | ✅ **主題數量遠遠更多**                                             |
| **分析洞察**      | ❌ 分析功能簡單                                                         | ✅ **分析功能豐富很多**                                             |
| **響應式預覽**    | ❌ 無行動裝置預覽                                                       | ✅ Web Editor可預覽行動裝置頁面                                     |
| **維運成本**      | 中等                                                                   | 較低                                                                 |


## 建議方案

基於實際體驗與功能比較，建議重新評估方案選擇：

### 框架哲學與設計思維

#### Mintlify：輕量易修改的開發者友好平台
- **核心理念**：基於Markdown的簡潔文檔管理
- **技術基礎**：MDX (Markdown + React)，前端開發者易上手
- **設計哲學**：透過程式碼庫即可完全控制文檔
- **優勢**：輕量、易修改、完全可控
- **限制**：複雜功能需要大量整合工作

#### GitBook：功能豐富的企業級協作平台
- **核心理念**：一站式文檔協作與管理
- **技術基礎**：自建平台，整合多種企業功能
- **設計哲學**：提供完整的文檔生態系統
- **優勢**：功能豐富、協作成熟、整合完善
- **限制**：複雜度高、學習曲線陡峭

### 選擇建議

#### 適合選擇 Mintlify 的場景：
- **技術團隊**：熟悉Markdown/React的開發團隊
- **簡單需求**：主要為API文檔，功能需求相對簡單
- **完全控制**：希望透過Git儲存庫完全控制文檔
- **快速部署**：需要快速建立和部署文檔

#### 適合選擇 GitBook 的場景：
- **企業需求**：需要複雜的協作和審核流程
- **多語言**：需要管理多語言文檔
- **整合需求**：需要與多種第三方軟體整合
- **非技術團隊**：團隊成員不熟悉程式開發
- **AI優化**：需要AI自動根據用戶反饋優化文檔
- **豐富主題**：需要多樣化的視覺主題選擇
- **數據分析**：需要詳細的用戶行為分析洞察
- **響應式設計**：需要預覽行動裝置顯示效果

### 最終建議
根據GMI的團隊技術能力和業務需求，建議：
- **短期**：如果團隊熟悉Markdown/前端開發，可優先考慮Mintlify
- **長期**：如果預期功能需求會越來越複雜，建議評估GitBook


## 參考

#### 競爭對手doc sites
### Together AI
- **文檔平台**：https://docs.together.ai/docs
- **技術框架**：Mintlify
- **特色功能**：API文檔自動生成、SDK展示

### Silicon Flow
- **文檔平台**：https://docs.siliconflow.com/en/api-reference/chat-completions/chat-completions
- **技術框架**：Mintlify
- **特色功能**：多語言支援、API參考文檔
