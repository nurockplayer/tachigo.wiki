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

## 第一次修正

一開始曾暫時把下面設定加到 `~/.zshenv`：

```bash
GIT_OPTIONAL_LOCKS=0
```

目標是讓 read-only Git command 減少 optional index lock。

後來 Claude Code 指出這個設定太粗，因為全域環境變數會影響所有 Git invocation，包括 commit、merge、pull、push 等 mutating operations。

後續驗證顯示，在簡單的臨時 repo 裡，`GIT_OPTIONAL_LOCKS=0` 不會阻止正常 `git add` / `git commit` 取得必要 lock。不過，全域設定仍然被視為不適合，因為我們要處理的是 read-only query，而不是改變所有 Git 指令的預設行為。

## 最終修正

移除 `~/.zshenv` 裡的全域設定：

```text
GIT_OPTIONAL_LOCKS=0
```

改成調整 Claude Code 的 RTK rewrite hook：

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

Mutating commands 保留正常 Git locking 行為：

- `rtk git add`
- `rtk git commit`
- `rtk git merge`
- `rtk git pull`
- `rtk git push`

## 驗證

確認 hook 語法：

```bash
bash -n ~/.claude/hooks/rtk-rewrite.sh
```

結果：

```text
hook_syntax_ok
```

確認全域 env var 已移除：

```bash
zsh -lc 'print ${GIT_OPTIONAL_LOCKS:-unset}'
```

結果：

```text
unset
```

直接測試 hook rewrite 行為：

```bash
printf '%s' '{"tool_input":{"command":"git status"}}' \
  | ~/.claude/hooks/rtk-rewrite.sh \
  | jq -r '.hookSpecificOutput.updatedInput.command'
```

結果：

```text
rtk git --no-optional-locks status
```

```bash
printf '%s' '{"tool_input":{"command":"git diff .github/"}}' \
  | ~/.claude/hooks/rtk-rewrite.sh \
  | jq -r '.hookSpecificOutput.updatedInput.command'
```

結果：

```text
rtk git --no-optional-locks diff .github/
```

```bash
printf '%s' '{"tool_input":{"command":"git commit -m test"}}' \
  | ~/.claude/hooks/rtk-rewrite.sh \
  | jq -r '.hookSpecificOutput.updatedInput.command // empty'
```

結果：

```text
rtk git commit -m test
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

> RTK / Claude Code rewrite hooks 會把 read-only Git query 轉成 RTK-managed Git command；這些 command 偶爾會執行過久，持有 optional index lock 或阻塞其他 Git 操作。修正應該限定在 read-only Git query，不應改變全域 Git 行為。

## 操作指引

手動做 read-only Git inspection 時，優先使用：

```bash
rtk git --no-optional-locks status
rtk git --no-optional-locks diff
rtk git --no-optional-locks log
rtk git --no-optional-locks show
rtk git --no-optional-locks branch
rtk git --no-optional-locks worktree
```

mutating Git operations 不要加 `--no-optional-locks`：

```bash
rtk git add
rtk git commit
rtk git pull
rtk git push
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
- RTK 升級後要重新檢查本機 hook，因為 `~/.claude/hooks/rtk-rewrite.sh` 可能被覆蓋。
- 如果 VS Code 持續產生長時間 `git blame` 或 `for-each-ref` process，另行檢查 VS Code Git extension 設定。
