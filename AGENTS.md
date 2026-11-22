# AGENTS.md — Antigravity CLI 官方文件同步與維護交接指南

本文件為接手維護本儲存庫（`AntigravityCLI_Document`）的 AI Agent 交接手冊。當 Google Antigravity CLI 官方文件更新時，請依循本指南偵測上游異動、抓取最新 Markdown 原文、正確改寫連結，並完成驗證與版控。

---

## 1. 專案定位與目錄結構

本儲存庫為 Google Antigravity CLI 官方英文 Markdown 文件的本地鏡像（目前共收錄 **46 份官方頁面** 與 **1 份索引檔**，作為離線查閱與後續正體中文翻譯的基準版本）：

```text
AntigravityCLI_Document/
├── AGENTS.md          # 本交接文件（給 AI Agent 的維護指南）
├── README.md          # 總覽索引（自動生成，對應所有本地檔案與官方來源 URL）
├── reference.md       # 官方 CLI 指令總表 (/docs/cli/reference)
├── commands/          # 30 個斜線指令詳情頁
│   ├── agents.md      # 13 個 CLI 專屬指令 (/docs/cli/commands/*)
│   ├── ...
│   ├── boost.md       # 17 個於 reference.md 收錄的跨產品共用指令
│   └── teamwork.md
└── guides/            # 15 個 CLI 使用指南 (/docs/cli/* 與 /docs/slash-commands)
    ├── using.md
    └── ...
```

### 收錄原則
- **語言**：所有鏡像文件維持官方英文原文 Markdown，不直接覆寫為翻譯內容（除非使用者明確要求另建翻譯）。
- **編碼與換行**：統一使用 **UTF-8** 編碼與 **LF（`\n`）** 換行字元，檔案結尾保留單一換行。

---

## 2. 官方文件來源與對照表 (`DOC_PAGES`)

### 上游來源入口
- **全站文件索引**：`https://antigravity.google/llms.txt`（列出所有官方文件頁面路徑，檢查 `### Antigravity CLI` 區塊與 `### Antigravity App` 中的斜線指令）。
- **更新日誌**：`https://antigravity.google/docs/changelog.md`（查看 `## Antigravity CLI` 段落確認近期新增或改名之指令/功能）。
- **Raw Markdown 網址規則**：Antigravity 官方每個文件頁面（如 `https://antigravity.google/docs/cli/reference`）皆提供原生 `.md` 鏡像，直接在路徑後方加上 `.md` 即可取得（例如 `https://antigravity.google/docs/cli/reference.md`）。

### 目前追蹤的 46 個頁面映射表

> **注意特殊映射**：部分跨產品共用頁面的官方 URL 與本地檔名不同（如 `/docs/dynamic-workflows` 對應 `commands/run-workflow.md`、`/docs/boost` 對應 `commands/boost.md`、`/docs/slash-commands` 對應 `guides/slash-commands.md`），更新時請保留既有檔名以免破壞跨文件連結。

#### 核心參考 (`reference`)
| 官方路徑 (`site_path`) | 本地路徑 (`local_path`) |
| --- | --- |
| `/docs/cli/reference` | `reference.md` |

#### CLI 專屬指令 (`commands/`, `cli_commands`)
| 官方路徑 (`site_path`) | 本地路徑 (`local_path`) |
| --- | --- |
| `/docs/cli/commands/agents` | `commands/agents.md` |
| `/docs/cli/commands/changelog` | `commands/changelog.md` |
| `/docs/cli/commands/codesearch` | `commands/codesearch.md` |
| `/docs/cli/commands/context` | `commands/context.md` |
| `/docs/cli/commands/credits` | `commands/credits.md` |
| `/docs/cli/commands/diff` | `commands/diff.md` |
| `/docs/cli/commands/effort` | `commands/effort.md` |
| `/docs/cli/commands/permissions` | `commands/permissions.md` |
| `/docs/cli/commands/resume` | `commands/resume.md` |
| `/docs/cli/commands/statusline` | `commands/statusline.md` |
| `/docs/cli/commands/title` | `commands/title.md` |
| `/docs/cli/commands/usage` | `commands/usage.md` |
| `/docs/cli/commands/voice` | `commands/voice.md` |

#### 跨產品共用斜線指令 (`commands/`, `shared_commands`)
| 官方路徑 (`site_path`) | 本地路徑 (`local_path`) |
| --- | --- |
| `/docs/commands/agy-customizations` | `commands/agy-customizations.md` |
| `/docs/commands/antigravity-guide` | `commands/antigravity-guide.md` |
| `/docs/commands/automation` | `commands/automation.md` |
| `/docs/boost` | `commands/boost.md` |
| `/docs/commands/browser` | `commands/browser.md` |
| `/docs/commands/btw` | `commands/btw.md` |
| `/docs/commands/compact` | `commands/compact.md` |
| `/docs/commands/generative-ui` | `commands/generative-ui.md` |
| `/docs/commands/goal` | `commands/goal.md` |
| `/docs/commands/grill-me` | `commands/grill-me.md` |
| `/docs/commands/learn` | `commands/learn.md` |
| `/docs/commands/mcp-app-development` | `commands/mcp-app-development.md` |
| `/docs/plan` | `commands/plan.md` |
| `/docs/dynamic-workflows` | `commands/run-workflow.md` |
| `/docs/commands/schedule` | `commands/schedule.md` |
| `/docs/swarm` | `commands/swarm.md` |
| `/docs/teamwork` | `commands/teamwork.md` |

#### CLI 使用指南 (`guides/`, `guides`)
| 官方路徑 (`site_path`) | 本地路徑 (`local_path`) |
| --- | --- |
| `/docs/cli/using` | `guides/using.md` |
| `/docs/cli/gcli-migration` | `guides/gcli-migration.md` |
| `/docs/cli/prompting` | `guides/prompting.md` |
| `/docs/cli/headless` | `guides/headless.md` |
| `/docs/cli/acp` | `guides/acp.md` |
| `/docs/cli/artifacts` | `guides/artifacts.md` |
| `/docs/cli/conversations` | `guides/conversations.md` |
| `/docs/cli/modes` | `guides/modes.md` |
| `/docs/cli/vim-editor-mode` | `guides/vim-editor-mode.md` |
| `/docs/cli/credits` | `guides/credits.md` |
| `/docs/cli/statusline` | `guides/statusline.md` |
| `/docs/cli/title` | `guides/title.md` |
| `/docs/cli/best-practices` | `guides/best-practices.md` |
| `/docs/cli/troubleshooting` | `guides/troubleshooting.md` |
| `/docs/slash-commands` | `guides/slash-commands.md` |

---

## 3. 連結改寫規範與常見陷阱

官方原始 `.md` 檔案中的連結皆為站內絕對路徑（例如 `/docs/cli/commands/agents`、`/docs/settings?tab=cli#permissions`、`/assets/image/...`）。保存至本地時必須嚴格套用以下規則：

1. **已鏡像的內部文件連結 → 轉為相對路徑**：
   - 先去除連結尾端的 `.md`、`/` 與 `?query`（例如 `?tab=cli`），比對是否位於 `DOC_PAGES` 映射表中。
   - 若存在於映射表，計算「目前檔案所在目錄」到「目標本地檔案」的相對路徑（統一使用正斜線 `/`），並**保留 `#fragment` 錨點**（移除無法在本地檔案系統解析的 `?query`）。
   - 範例：在 `reference.md` 中的 `/docs/swarm#live-board` → `commands/swarm.md#live-board`；在 `commands/boost.md` 中的 `/docs/teamwork` → `teamwork.md`；在 `commands/agents.md` 中的 `/docs/cli/modes` → `../guides/modes.md`。
2. **未鏡像的站內頁面或圖片資產 → 補全官方網域**：
   - 若路徑以單一 `/` 開頭（非 `//`）且不在 `DOC_PAGES` 中（例如 `/docs/install`、`/docs/subagents`、`/assets/image/...`），直接於前方加上 `https://antigravity.google`，並完整保留 `?query` 與 `#fragment`。
3. **⛔ 關鍵陷阱：行內程式碼標籤內嵌於連結標題（Inline Code Inside Link Labels）**：
   - 官方表格大量使用如下寫法：
     `` **[`/agents`](/docs/cli/commands/agents)** `` 或 `` [`/btw`](/docs/commands/btw) ``
   - **禁止使用 `re.split(r'(`+[^`]*`+)', line)` 分割字串後再匹配連結**！因為分割 `` `/agents` `` 會把前方的 `[` 與後方的 `](/docs/cli/commands/agents)` 拆散到不同片段，導致連結完全無法被改寫。
   - **正確作法**：先掃描整行找出所有行內反引號區間 `(start, end)`，再對整行執行 Markdown 連結正規表達式匹配，僅在「連結起點 `[`（`m.start()`）」或「目標 URL 起點（`m.start(2)`）」落於反引號區間內時才跳過（表示整個 `[foo](/bar)` 本身就是程式碼範例）；同時跳過 fenced code blocks（```` ``` ```` 或 `~~~`）內的內容。

---

## 4. 標準更新作業流程

### 步驟 1：偵測上游異動（新增、更名或移除的頁面）
1. 抓取 `https://antigravity.google/llms.txt` 與 `https://antigravity.google/docs/cli/reference.md`。
2. 比對下列位置是否出現尚未收錄於 `DOC_PAGES` 的頁面：
   - `llms.txt` 中 `### Antigravity CLI` 區塊底下的所有連結。
   - `reference.md` 中 `## Core slash commands` 表格內的所有指令詳情連結（包含 `/docs/cli/commands/*` 與 `/docs/commands/*` 等）。
   - 可順便讀取 `https://antigravity.google/docs/changelog.md` 的 `## Antigravity CLI` 區段確認新指令。
3. 若有新增頁面：
   - CLI 專屬指令或共用斜線指令請加入 `commands/<slug>.md`。
   - CLI 功能指南請加入 `guides/<slug>.md`。
   - 同步更新本文件（`AGENTS.md`）第 2 節表格與下方腳本中的 `DOC_PAGES`。

### 步驟 2：執行同步與連結改寫腳本

> **環境限制提醒**：本機環境所有 Python 執行一律透過 **`uv run`**，切勿直接呼叫 `python` 或 `pip`。請將下方腳本寫入暫存檔（例如系統暫存目錄或對話的 scratch 目錄）後執行，任務結束後刪除暫存腳本。

````python
from __future__ import annotations

import concurrent.futures
import os
import re
import sys
import urllib.request
from pathlib import Path

BASE_URL = "https://antigravity.google"
WORKSPACE = Path(r"C:\Users\DIDI\Documents\Git\TraditionalChineseTranslation\AntigravityCLI_Document")

DOC_PAGES: list[tuple[str, str, str]] = [
    ("/docs/cli/reference", "reference.md", "reference"),
    # CLI-specific commands (/docs/cli/commands/*)
    ("/docs/cli/commands/agents", "commands/agents.md", "cli_commands"),
    ("/docs/cli/commands/changelog", "commands/changelog.md", "cli_commands"),
    ("/docs/cli/commands/codesearch", "commands/codesearch.md", "cli_commands"),
    ("/docs/cli/commands/context", "commands/context.md", "cli_commands"),
    ("/docs/cli/commands/credits", "commands/credits.md", "cli_commands"),
    ("/docs/cli/commands/diff", "commands/diff.md", "cli_commands"),
    ("/docs/cli/commands/effort", "commands/effort.md", "cli_commands"),
    ("/docs/cli/commands/permissions", "commands/permissions.md", "cli_commands"),
    ("/docs/cli/commands/resume", "commands/resume.md", "cli_commands"),
    ("/docs/cli/commands/statusline", "commands/statusline.md", "cli_commands"),
    ("/docs/cli/commands/title", "commands/title.md", "cli_commands"),
    ("/docs/cli/commands/usage", "commands/usage.md", "cli_commands"),
    ("/docs/cli/commands/voice", "commands/voice.md", "cli_commands"),
    # Cross-surface slash commands
    ("/docs/commands/agy-customizations", "commands/agy-customizations.md", "shared_commands"),
    ("/docs/commands/antigravity-guide", "commands/antigravity-guide.md", "shared_commands"),
    ("/docs/commands/automation", "commands/automation.md", "shared_commands"),
    ("/docs/boost", "commands/boost.md", "shared_commands"),
    ("/docs/commands/browser", "commands/browser.md", "shared_commands"),
    ("/docs/commands/btw", "commands/btw.md", "shared_commands"),
    ("/docs/commands/compact", "commands/compact.md", "shared_commands"),
    ("/docs/commands/generative-ui", "commands/generative-ui.md", "shared_commands"),
    ("/docs/commands/goal", "commands/goal.md", "shared_commands"),
    ("/docs/commands/grill-me", "commands/grill-me.md", "shared_commands"),
    ("/docs/commands/learn", "commands/learn.md", "shared_commands"),
    ("/docs/commands/mcp-app-development", "commands/mcp-app-development.md", "shared_commands"),
    ("/docs/plan", "commands/plan.md", "shared_commands"),
    ("/docs/dynamic-workflows", "commands/run-workflow.md", "shared_commands"),
    ("/docs/commands/schedule", "commands/schedule.md", "shared_commands"),
    ("/docs/swarm", "commands/swarm.md", "shared_commands"),
    ("/docs/teamwork", "commands/teamwork.md", "shared_commands"),
    # CLI Guides
    ("/docs/cli/using", "guides/using.md", "guides"),
    ("/docs/cli/gcli-migration", "guides/gcli-migration.md", "guides"),
    ("/docs/cli/prompting", "guides/prompting.md", "guides"),
    ("/docs/cli/headless", "guides/headless.md", "guides"),
    ("/docs/cli/acp", "guides/acp.md", "guides"),
    ("/docs/cli/artifacts", "guides/artifacts.md", "guides"),
    ("/docs/cli/conversations", "guides/conversations.md", "guides"),
    ("/docs/cli/modes", "guides/modes.md", "guides"),
    ("/docs/cli/vim-editor-mode", "guides/vim-editor-mode.md", "guides"),
    ("/docs/cli/credits", "guides/credits.md", "guides"),
    ("/docs/cli/statusline", "guides/statusline.md", "guides"),
    ("/docs/cli/title", "guides/title.md", "guides"),
    ("/docs/cli/best-practices", "guides/best-practices.md", "guides"),
    ("/docs/cli/troubleshooting", "guides/troubleshooting.md", "guides"),
    ("/docs/slash-commands", "guides/slash-commands.md", "guides"),
]

SITE_TO_LOCAL: dict[str, str] = {s: l for s, l, _ in DOC_PAGES}
INLINE_LINK_RE = re.compile(r'(!?\[(?:[^\[\]]|\[[^\]]*\])*\])\(([^()\n]+)\)')
REF_LINK_RE = re.compile(r'^(\[[^\]]+\]:\s*)(\S+)(.*)$')
HREF_RE = re.compile(r'href=["\'](/[^"\']*)["\']')


def fetch_markdown(site_path: str) -> tuple[str, str]:
    url = f"{BASE_URL}{site_path}.md"
    req = urllib.request.Request(url, headers={"User-Agent": "AntigravityCLI-DocMirror/1.0"})
    with urllib.request.urlopen(req, timeout=30) as resp:
        if getattr(resp, "status", 200) != 200:
            raise RuntimeError(f"HTTP {resp.status} for {url}")
        content = resp.read().decode("utf-8")
    if not content.strip():
        raise RuntimeError(f"Empty response for {url}")
    return site_path, content


def normalize_site_path(path: str) -> str:
    if path.endswith(".md"):
        path = path[:-3]
    if len(path) > 1 and path.endswith("/"):
        path = path[:-1]
    return path


def rewrite_target(raw_target: str, current_local_path: str) -> str:
    match = re.match(r'^(\S+)(\s+["\'].*["\'])?$', raw_target.strip())
    if not match:
        return raw_target
    url_part, title_part = match.group(1), match.group(2) or ""
    if not url_part.startswith("/") or url_part.startswith("//"):
        return raw_target

    fragment = ""
    base_and_query = url_part
    if "#" in base_and_query:
        base_and_query, frag = base_and_query.split("#", 1)
        fragment = f"#{frag}"

    norm_path = normalize_site_path(base_and_query.split("?", 1)[0])
    if norm_path in SITE_TO_LOCAL:
        target_local = SITE_TO_LOCAL[norm_path]
        current_dir = os.path.dirname(current_local_path) or "."
        rel = os.path.relpath(target_local, start=current_dir).replace("\\", "/")
        return f"{rel}{fragment}{title_part}"

    return f"{BASE_URL}{url_part}{title_part}"


def find_code_spans(line: str) -> list[tuple[int, int]]:
    spans: list[tuple[int, int]] = []
    i, n = 0, len(line)
    while i < n:
        if line[i] == "`":
            j = i
            while j < n and line[j] == "`":
                j += 1
            tick_len = j - i
            k = j
            while k < n:
                if line[k] == "`":
                    m = k
                    while m < n and line[m] == "`":
                        m += 1
                    if m - k == tick_len:
                        spans.append((i, m))
                        i = m
                        break
                    k = m
                else:
                    k += 1
            else:
                i = j
        else:
            i += 1
    return spans


def in_spans(pos: int, spans: list[tuple[int, int]]) -> bool:
    return any(s <= pos < e for s, e in spans)


def rewrite_links(content: str, current_local_path: str) -> str:
    out_lines: list[str] = []
    in_fence, fence_char, fence_len = False, "", 0

    for line in content.splitlines(keepends=True):
        stripped = line.lstrip()
        fence_match = re.match(r'^(`{3,}|~{3,})', stripped)
        if fence_match:
            marker = fence_match.group(1)
            if not in_fence:
                in_fence, fence_char, fence_len = True, marker[0], len(marker)
            elif marker[0] == fence_char and len(marker) >= fence_len and stripped[len(marker):].strip() == "":
                in_fence = False
            out_lines.append(line)
            continue
        if in_fence:
            out_lines.append(line)
            continue

        spans = find_code_spans(line)
        new_line = INLINE_LINK_RE.sub(
            lambda m: m.group(0)
            if (in_spans(m.start(), spans) or in_spans(m.start(2), spans))
            else f"{m.group(1)}({rewrite_target(m.group(2), current_local_path)})",
            line,
        )

        ref_m = REF_LINK_RE.match(new_line.rstrip("\r\n"))
        if ref_m:
            suffix = new_line[len(new_line.rstrip("\r\n")):]
            new_line = f"{ref_m.group(1)}{rewrite_target(ref_m.group(2), current_local_path)}{ref_m.group(3)}{suffix}"

        out_lines.append(new_line)
    return "".join(out_lines)


def extract_title(content: str, fallback: str) -> str:
    for line in content.splitlines():
        if line.strip().startswith("# "):
            return line.strip()[2:].strip()
    return fallback


def verify_all() -> int:
    # 檢查所有檔案（排除 AGENTS.md 本身）之連結完整性
    md_files = sorted(p for p in WORKSPACE.rglob("*.md") if p.name != "AGENTS.md")
    issues = 0
    for fpath in md_files:
        text = fpath.read_text(encoding="utf-8")
        if not text.strip():
            print(f"EMPTY: {fpath}", file=sys.stderr)
            issues += 1
            continue
        in_fence, fence_char, fence_len = False, "", 0
        for lineno, line in enumerate(text.splitlines(), 1):
            stripped = line.lstrip()
            fm = re.match(r'^(`{3,}|~{3,})', stripped)
            if fm:
                marker = fm.group(1)
                if not in_fence:
                    in_fence, fence_char, fence_len = True, marker[0], len(marker)
                elif marker[0] == fence_char and len(marker) >= fence_len and stripped[len(marker):].strip() == "":
                    in_fence = False
                continue
            if in_fence:
                continue
            spans = find_code_spans(line)
            for m in INLINE_LINK_RE.finditer(line):
                if in_spans(m.start(), spans) or in_spans(m.start(2), spans):
                    continue
                target = m.group(2).strip().split()[0]
                if target.startswith("/") and not target.startswith("//"):
                    print(f"ROOT_LINK: {fpath.name}:{lineno} -> {target}", file=sys.stderr)
                    issues += 1
                elif not target.startswith(("http://", "https://", "mailto:", "#")):
                    target_file = target.split("#", 1)[0].split("?", 1)[0]
                    if target_file and not (fpath.parent / target_file).resolve().exists():
                        print(f"BROKEN: {fpath.name}:{lineno} -> {target}", file=sys.stderr)
                        issues += 1
            for hm in HREF_RE.finditer(line):
                if not in_spans(hm.start(), spans):
                    print(f"HREF: {fpath.name}:{lineno} -> {hm.group(1)}", file=sys.stderr)
                    issues += 1
    return issues


def main() -> int:
    results: dict[str, str] = {}
    with concurrent.futures.ThreadPoolExecutor(max_workers=10) as pool:
        futs = {pool.submit(fetch_markdown, s): s for s, _, _ in DOC_PAGES}
        for fut in concurrent.futures.as_completed(futs):
            s_path, content = fut.result()
            results[s_path] = content

    titles: dict[str, str] = {}
    for site_path, local_path, _ in DOC_PAGES:
        raw = results[site_path]
        rewritten = rewrite_links(raw, local_path).replace("\r\n", "\n")
        if not rewritten.endswith("\n"):
            rewritten += "\n"
        dest = WORKSPACE / local_path
        dest.parent.mkdir(parents=True, exist_ok=True)
        dest.write_text(rewritten, encoding="utf-8", newline="\n")
        titles[site_path] = extract_title(raw, site_path)

    # 重新產生 README.md（略，請依既有 README.md 格式輸出三張分類表格）
    issues = verify_all()
    print(f"Synced {len(DOC_PAGES)} docs; verification issues: {issues}")
    return 1 if issues else 0


if __name__ == "__main__":
    raise SystemExit(main())
````

> **提醒**：上方範本中的 `README.md` 生成邏輯請保留既有格式（包含 `## Core Reference`、`### CLI-Specific Commands`、`### Cross-Surface Slash Commands`、`## CLI Guides (\`guides/\`)`），確保有新增或移除頁面時索引會同步更新。

### 步驟 3：驗證與檢查差異
1. 確認同步腳本輸出 `verification issues: 0`。
2. 執行 `git status` 與 `git diff` 檢視此次上游究竟改動了哪些指令、參數或設定鍵（注意檢查是否有官方已下架或改名的頁面）。
3. 若發現有已下架頁面（HTTP 404），先確認 `llms.txt` 與 `reference.md` 是否已移除該頁面或移動至新路徑，再決定刪除舊檔或更新映射，並向使用者回報差異。

### 步驟 4：Git Commit 規範
- **未經使用者明確要求，切勿自行執行 `git commit`**。
- 使用者要求提交時：
  - **提交者身分**：一律使用 `abc0922001 <abc0922001@hotmail.com>`。
  - **Commit Message 語言與格式**：依 `git-commit` 規範並使用**正體中文（zh-TW）**撰寫，主旨行以動詞開頭（建議 50 字元內、結尾無句點），空一行後於內文說明更新範圍與變動摘要（Why / How）。
