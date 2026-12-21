# Claude Code Remote Control（/rc）與 Cloud session（--cloud）比較表

| 項目 | Remote Control（`/rc`） | Cloud session（`--cloud`） |
| --- | --- | --- |
| 執行位置 | 在**你自己的電腦**上執行：Claude Code 行程、檔案系統、本機工具（Xcode、資料庫、VPN、已登入的 CLI）都在本機，手機或網頁只是遠端操作介面。 | 在 **Anthropic 託管的雲端容器**內執行：每個 session 一個隔離、暫時性的 Linux 容器，啟動時從 GitHub 重新 clone repo，網路依環境的 network policy 管控。 |
| 電腦關機或睡眠是否中斷 | **會中斷**。本機行程停止或斷網時，遠端就連不上；電腦喚醒、Claude Code 仍在執行時可重新連線，但睡眠期間任務不會繼續跑。 | **不會中斷**。任務在雲端繼續執行，與本機是否開機無關；只有容器閒置過久被回收時才會結束（未 commit/push 的內容會遺失）。 |
| 如何從手機查看 | 在 Claude App（iOS／Android）或 claude.ai/code 的 session 清單中找到該 Remote Control 連線，即可即時查看輸出、回覆、核准權限提示。 | 同樣在 Claude App 或 claude.ai/code 開啟該 cloud session；可隨時查看進度、追加指令，完成時也可收到通知。 |
| 成果怎麼帶回本機 | **不需要帶回**：所有修改直接寫在本機工作目錄，跟你自己在終端機操作的結果完全相同。 | 透過 **git**：雲端 session 把修改 commit 並 push 到 `claude/...` 分支，本機再 `git fetch` + `git checkout`／`merge`；或用 `claude --teleport` 把 session（含對話脈絡與分支）拉回本機繼續做。 |
| 適合情境 | 需要本機專屬資源的工作（本機 build、模擬器、USB 裝置、內網／VPN、私有憑證）；人暫時離開座位、但電腦保持開機，想用手機盯進度或批准操作。 | 長時間、可平行化、與本機環境無關的工作（重構、寫文件、跑測試、修 CI）；想同時開多個任務、或要關機／帶筆電出門時仍讓任務持續進行。 |

## 使用建議

1. **先問「需不需要我的電腦」再選模式**：任務依賴本機獨有的工具、檔案或網路（VPN、內網、GPU、已登入的雲端 CLI），選 `/rc`；只需要 repo 與公開套件即可完成，優先選 `--cloud`，讓本機可以關機或做別的事。
2. **用 `/rc` 時記得防止電腦睡眠**：長任務前調整電源設定（macOS 可用 `caffeinate`，Windows 調整「睡眠」設定），並接上電源；否則筆電闔上或自動睡眠，任務就停在半途。
3. **用 `--cloud` 時把 git 當成唯一交付管道**：容器是暫時性的，要求 Claude 在專屬分支上 commit 並 push，回到本機以 `git fetch` 檢視差異或用 `claude --teleport` 接手；敏感金鑰改用環境的 network secrets 設定，不要寫進 repo 或環境變數。
