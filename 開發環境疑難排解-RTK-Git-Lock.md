> ⚠️ **此頁為歷史封存內容，非 source of truth。**
> tachigo 工程／技術文件正式入口為 [Dev Portal](https://tachigo-dev-portal.pages.dev/tachigo/) 與 repo `docs/`。本頁保留供歷史參考，可能已過時，不應作為實作依據。背景見 [discussion #877](https://github.com/nurockplayer/tachigo/discussions/877)。

# 開發環境疑難排解：RTK Git Lock

日期：2026-04-12

## 摘要

一次文件更新途中，多個 Git 指令變得非常慢或看起來卡住：

- `git status`
- `git diff --stat`
- `git switch develop`
- `rtk git diff .github/`
- `rtk git status`

表面症狀是 `.git/index.lock` 看起來像 stale lock，但 lock 本身不是根因。實際觀察到 lock 是由 RTK / Claude Code command rewrite 產生的長時間 Git process 持有。

## 影響

- 本機 Git 操作被阻塞或延遲。
- `git switch develop` 在另一個 Git process 持有或操作 index 時卡住。
- 後續 `git status`、`git diff`、`git switch` 等指令排隊等同一個 lock 或長時間 Git process。
- 為了避免把 feature branch 上的其他 commit 一起推到 `develop`，當時的 `AGENTS.md` 文件更新改用 GitHub API 直接基於遠端 `develop` 建 commit。

## 觀察到的證據

Process inspection 顯示曾有長時間執行的指令：

```text
rtk git diff .github/
/opt/homebrew/bin/git diff --stat .github/
rtk git status
/opt/homebrew/bin/git status --porcelain -b
```

`lsof` 顯示其中一個 Git child process 持有：

```text
.git/index.lock
```

同一個 Git process 是由 RTK / Claude Code task wrapper 啟動，stdout / stderr pipe 也接回 RTK output handling。一開始看起來像 IDE Git 問題，但實際持有 `.git/index.lock` 的 process 是 RTK-spawned Git。

VS Code 同時也有背景 Git process，例如 `git blame`、`git for-each-ref`、`git status -z -uall`。這些 process 會增加噪音與 Git 併發，但當時觀察到主要持 lock 的不是 VS Code。

## 初始假設

初始假設是：

> 由 RTK rewrite 產生的 read-only Git command，可能持有 optional Git index lock 太久，導致其他 Git 操作被阻塞。

這和當時看到的 stalled commands 與 `.git/index.lock` 符合。

## 嘗試過的修正

一開始曾暫時把下面設定加到 `~/.zshenv`：

```bash
GIT_OPTIONAL_LOCKS=0
```

目標是讓 read-only Git command 減少 optional index lock。

後來 Claude Code 指出這個設定太粗，因為全域環境變數會影響所有 Git invocation，包括 commit、merge、pull、push 等 mutating operations。

後續驗證顯示，在簡單的臨時 repo 裡，`GIT_OPTIONAL_LOCKS=0` 不會阻止正常 `git add` / `git commit` 取得必要 lock。

第二次嘗試是調整 Claude Code 的 RTK rewrite hook：

```text
~/.claude/hooks/rtk-rewrite.sh
```

hook 現在只針對 read-only RTK Git rewrite 插入 `--no-optional-locks`：

```bash
case "$REWRITTEN" in
  "rtk git status"*|"rtk git diff"*|"rtk git log"*|"rtk git show"*|"rtk git branch"*|"rtk git worktree"*)
    if [[ "$REWRITTEN" != *"--no-optional-locks"* ]]; then
      REWRITTEN="${REWRITTEN/rtk git /rtk git --no-optional-locks }"
    fi
    ;;
esac
```

這個方向比較精準，但後來確認不可行。RTK 有 hook integrity check，安裝 hook 時會記錄 script hash。手動修改 hook 會造成 hash mismatch，`rtk verify` 失敗：

```text
FAIL  hook integrity check FAILED
Expected: ef0d630994fd7ef5f2b84fb66cd6249c493bb8736bcacd4734d7c798125018fb
Actual:   481ae0e1200b816908b9048cbdb0dcdb916f281d4c365d94feef34928ddabea0
```

因此手改 hook 不是可維護方案。

## 最終修正

採用 `GIT_OPTIONAL_LOCKS=0`，但保留 RTK 官方 hook，不手動修改 hook。

`~/.zshenv` 目前保留：

```bash
# Keep read-only Git queries from taking optional index locks in agent/IDE shells.
# Required because RTK hook integrity prevents manual per-command hook edits.
export GIT_OPTIONAL_LOCKS=0
```

Claude Code RTK hook 用官方方式還原：

```bash
rtk init -g --auto-patch
```

這會讓 hook hash 回到 RTK 記錄值，避免 integrity check 失敗。雖然全域 env 影響所有 shell session，但實測 `GIT_OPTIONAL_LOCKS=0` 不會阻止正常 `git add` / `git commit` 取得必要 lock；它主要避免 Git 做 optional index refresh / cache update 時拿 lock。

Mutating commands 維持正常 Git locking 行為：

- `rtk git add`
- `rtk git commit`
- `rtk git merge`
- `rtk git pull`
- `rtk git push`

## 驗證

確認 RTK hook integrity：

```bash
rtk verify
```

結果：

```text
PASS  hook integrity verified
141/141 tests passed
```

確認 hook hash 與 RTK 記錄一致：

```bash
shasum -a 256 ~/.claude/hooks/rtk-rewrite.sh
cat ~/.claude/hooks/.rtk-hook.sha256
```

結果：

```text
ef0d630994fd7ef5f2b84fb66cd6249c493bb8736bcacd4734d7c798125018fb
ef0d630994fd7ef5f2b84fb66cd6249c493bb8736bcacd4734d7c798125018fb  rtk-rewrite.sh
```

確認新 shell 讀到 env var：

```bash
zsh -lc 'print ${GIT_OPTIONAL_LOCKS:-unset}'
```

結果：

```text
0
```

確認 RTK 正常執行：

```bash
rtk git status
git status --short --untracked-files=no
```

確認沒有 Git lock 殘留：

```bash
find .git -maxdepth 2 -name '*.lock' -ls
```

結果：

```text
<no output>
```

## 目前診斷

最可能的根因：

> RTK / Claude Code rewrite hooks 會把 read-only Git query 轉成 RTK-managed Git command；這些 command 偶爾會執行過久，持有 optional index lock 或阻塞其他 Git 操作。理想修正應該在 RTK rewrite registry 對 read-only Git commands 自動加 `--no-optional-locks`。在 RTK upstream 支援前，本機採用 `GIT_OPTIONAL_LOCKS=0` 作為 workaround，避免手動修改 hook 破壞 integrity check。

## 操作指引

目前本機採用 `~/.zshenv`：

```bash
export GIT_OPTIONAL_LOCKS=0
```

不要手動修改：

```text
~/.claude/hooks/rtk-rewrite.sh
```

如果 hook 被手動改過，使用下列指令還原：

```bash
rtk init -g --auto-patch
rtk verify
```

## 如果 Git 又卡住

1. 檢查 lock file：

   ```bash
   find .git -maxdepth 2 -name '*.lock' -ls
   ```

2. 找出長時間 Git / RTK process：

   ```bash
   ps -Ao pid,ppid,etime,stat,command | rg 'git |rtk git'
   ```

3. 檢查誰持有 lock：

   ```bash
   lsof .git/index.lock
   ```

4. 如果持有者是 stale read-only `rtk git status` / `rtk git diff` task，先停止該 process，不要第一時間手動刪 lock。

5. 只有在確認沒有任何 Git process 持有 lock 後，才手動刪 `.git/index.lock`。

## 後續事項

- 可以考慮 upstream 到 RTK rewrite registry，讓 `rtk rewrite 'git status'` 直接產生 `rtk git --no-optional-locks status`。
- 不要手動 patch `~/.claude/hooks/rtk-rewrite.sh`，否則 RTK hook integrity check 會失敗。
- RTK 升級後重新跑 `rtk verify`，確認 hook integrity 與 rewrite 行為。
- 如果 VS Code 持續產生長時間 `git blame` 或 `for-each-ref` process，另行檢查 VS Code Git extension 設定。
