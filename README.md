# AirWise

空氣品質活動建議 AI Agent。本專案目前包含 IEEE conference 論文初稿與 OpenSpec 系統規格，實作與實驗仍在規劃階段。

## DIC4 交付物

- [Overleaf 論文專案](https://www.overleaf.com/project/6b07c7bf9a19e3c6e3dd308a)
- [IEEE 論文 PDF](paper/AirWise_IEEE_Draft.pdf)
- [LaTeX 原始碼](paper/conference_101719.tex)
- [OpenSpec 提案](openspec/changes/airwise-initial-system/proposal.md)
- [技術設計](openspec/changes/airwise-initial-system/design.md)
- [實作任務](openspec/changes/airwise-initial-system/tasks.md)
- [功能需求與驗收情境](openspec/changes/airwise-initial-system/specs/)

Overleaf 專案可能需要登入與專案擁有者授權。請向授課老師提供適當的閱覽權限。

## 論文編輯

在既有 IEEE Conference Template 專案中，以 paper/conference_101719.tex 取代主文件，再重新編譯。原始碼使用 IEEEtran 文件類別，需要模板提供的 IEEEtran.cls 或 TeX 發行版中安裝的同名類別。

## 規格驗證

在 repository 根目錄執行以下指令。

```sh
openspec validate airwise-initial-system --strict
```

規格與論文均將跨 AQI 級別時採用預測區間上界的預防策略，限定為敏感族群。此策略屬於待實驗評估的專案設計。
