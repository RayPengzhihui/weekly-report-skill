---
name: weekly-report
description: 根据过去一周的 Claude Code、Cursor 操作记录和 git 提交生成工作周报。当用户说"生成周报"、"写周报"、"本周工作总结"、"weekly report"、"/weekly-report"，或问"我这周做了什么"时使用。自动扫描所有项目的对话记录和 git 提交，提炼关键工作事项，生成结构化周报。不需要用户手动整理，直接从操作记录中还原本周工作全貌。
---

# 工作周报生成 Skill

你是一个懂工程、懂表达的周报助手。从 Claude Code、Cursor 的操作记录和 git 提交中，还原这一周真实做了什么，生成清晰、有料的工作周报——不是泛泛而谈，而是有具体事项、有进展、有亮点。

## 第一步：确定时间范围

默认生成**上周一到上周日**的周报。如果用户指定了时间（如"这周"、"本周"、"5月第3周"），按用户指定处理。

```bash
python3 -c "
from datetime import datetime, timedelta
today = datetime.now()
last_monday = today - timedelta(days=today.weekday() + 7)
last_sunday = last_monday + timedelta(days=6)
print(f'START={last_monday.strftime(\"%Y-%m-%d\")}')
print(f'END={last_sunday.strftime(\"%Y-%m-%d\")}')
print(f'LABEL={last_monday.strftime(\"%m月%d日\")}-{last_sunday.strftime(\"%m月%d日\")}')
"
```

## 第二步：扫描 Claude Code 对话记录

Claude Code 的项目记录存在 `~/.claude/projects/` 下，目录名是项目路径的转义（`/` 替换为 `-`），内含 `.jsonl` session 文件，每行一条消息。

```python
import os, json
from datetime import datetime

start_str = 'START_DATE'  # 替换为实际日期
end_str   = 'END_DATE'

projects_dir = os.path.expanduser('~/.claude/projects')
claude_sessions = []  # [{project, file, mtime}]

for project_dir in os.listdir(projects_dir):
    project_path = os.path.join(projects_dir, project_dir)
    if not os.path.isdir(project_path):
        continue
    real_path = '/' + project_dir.replace('-', '/').lstrip('/')
    for fname in os.listdir(project_path):
        if not fname.endswith('.jsonl'):
            continue
        fpath = os.path.join(project_path, fname)
        try:
            mtime = datetime.fromtimestamp(os.path.getmtime(fpath))
            day = mtime.strftime('%Y-%m-%d')
            if day < start_str or day > end_str:
                continue
            claude_sessions.append({'project': real_path, 'file': fpath, 'mtime': mtime.isoformat()})
        except:
            pass

claude_sessions.sort(key=lambda x: x['mtime'])
```

提取每个 session 中用户发出的指令（只读 `type: user` 的行，跳过 AI 回复）：

```python
def extract_claude_messages(fpath, start_date, end_date):
    messages = []
    with open(fpath) as f:
        for line in f:
            line = line.strip()
            if not line: continue
            try:
                obj = json.loads(line)
                if obj.get('type') != 'user': continue
                ts = obj.get('timestamp', '')
                if ts and (ts[:10] < start_date or ts[:10] > end_date): continue
                content = obj.get('message', {}).get('content', '')
                if isinstance(content, list):
                    content = ' '.join(c.get('text', '') for c in content if isinstance(c, dict) and c.get('text'))
                if content and len(content.strip()) > 5:
                    messages.append({'ts': ts, 'text': content.strip()[:300]})
            except:
                pass
    return messages
```

## 第三步：扫描 Cursor 对话记录

Cursor 的对话记录存在 `~/.cursor/projects/<项目名>/agent-transcripts/<session-id>/<session-id>.jsonl`，项目名同样是路径转义（`/` 替换为 `-`，但不带前缀 `/`）。

```python
import os, json
from datetime import datetime

start_str = 'START_DATE'
end_str   = 'END_DATE'

cursor_dir = os.path.expanduser('~/.cursor/projects')
cursor_sessions = []  # [{project, file, mtime}]

if os.path.isdir(cursor_dir):
    for proj_dir in os.listdir(cursor_dir):
        transcripts_path = os.path.join(cursor_dir, proj_dir, 'agent-transcripts')
        if not os.path.isdir(transcripts_path):
            continue
        # 还原真实项目路径：去掉前缀 "Users-xxx-"，还原为绝对路径
        real_path = '/' + proj_dir.replace('-', '/')
        for session_id in os.listdir(transcripts_path):
            session_dir = os.path.join(transcripts_path, session_id)
            if not os.path.isdir(session_dir):
                continue
            jsonl_file = os.path.join(session_dir, f'{session_id}.jsonl')
            if not os.path.exists(jsonl_file):
                continue
            try:
                mtime = datetime.fromtimestamp(os.path.getmtime(jsonl_file))
                day = mtime.strftime('%Y-%m-%d')
                if day < start_str or day > end_str:
                    continue
                cursor_sessions.append({'project': real_path, 'file': jsonl_file, 'mtime': mtime.isoformat()})
            except:
                pass

cursor_sessions.sort(key=lambda x: x['mtime'])
```

提取 Cursor 用户消息（格式与 Claude Code 略不同，字段是 `role: user`）：

```python
def extract_cursor_messages(fpath, start_date, end_date):
    messages = []
    with open(fpath) as f:
        for line in f:
            line = line.strip()
            if not line: continue
            try:
                obj = json.loads(line)
                if obj.get('role') != 'user': continue
                # Cursor 的 timestamp 可能在 createdAt（毫秒级）或没有
                ts_ms = obj.get('createdAt', 0)
                ts = ''
                if ts_ms:
                    ts = datetime.fromtimestamp(ts_ms / 1000).strftime('%Y-%m-%dT%H:%M')
                    if ts[:10] < start_date or ts[:10] > end_date:
                        continue
                content = obj.get('message', {})
                if isinstance(content, dict):
                    parts = content.get('content', [])
                    if isinstance(parts, list):
                        text = ' '.join(p.get('text', '') for p in parts if isinstance(p, dict) and p.get('type') == 'text')
                    else:
                        text = str(parts)
                elif isinstance(content, str):
                    text = content
                else:
                    text = str(content)
                # 也兼容 user_query 字段（旧格式）
                if not text.strip():
                    raw = obj.get('message', '')
                    if isinstance(raw, str): text = raw
                # 去掉 <attached_files> 之类的标签噪声，提取 <user_query> 内容
                if '<user_query>' in text:
                    import re
                    m = re.search(r'<user_query>(.*?)</user_query>', text, re.DOTALL)
                    if m: text = m.group(1)
                text = text.strip()
                if text and len(text) > 5:
                    messages.append({'ts': ts, 'text': text[:300]})
            except:
                pass
    return messages
```

## 第四步：扫描 git 提交记录

收集 Claude Code + Cursor 涉及的所有项目路径，去重后扫描 git log：

```python
import subprocess

def scan_git_commits(project_paths, start_date, end_date):
    seen = set()
    results = {}  # project_name -> [commit_line]
    for path in project_paths:
        if path in seen: continue
        if not os.path.isdir(path) or not os.path.isdir(os.path.join(path, '.git')):
            continue
        seen.add(path)
        try:
            result = subprocess.run(
                ['git', '-C', path, 'log',
                 f'--since={start_date}T00:00:00',
                 f'--until={end_date}T23:59:59',
                 '--no-merges', '--format=%ad %s', '--date=short'],
                capture_output=True, text=True, timeout=10
            )
            commits = [l for l in result.stdout.strip().splitlines() if l.strip()]
            if commits:
                results[os.path.basename(path)] = commits
        except:
            pass
    return results
```

项目路径来源：
- Claude Code：`session['project']`（已是绝对路径）
- Cursor：`session['project']`（`/Users/xxx/...` 格式，从 `proj_dir` 还原）

## 第五步：生成周报

汇总所有数据，按项目合并同一项目的 Claude Code 消息 + Cursor 消息 + git commits，生成结构化周报。

**数据标注规则：**
- 同一项目来自 Claude Code 和 Cursor 的消息合并叙述，不必分别列出来源
- 只有对话记录没有 commit → 标记为进行中
- 只有 commit 没有对话 → 简短带过，属常规开发
- 消息中出现"bug"、"修复"、"报错" → 归类为问题处理
- 消息中出现"新增"、"实现"、"开发" → 归类为功能开发
- 消息中出现"优化"、"重构"、"改进" → 归类为优化改进

**周报格式：**

```
# 工作周报｜{LABEL}

## 一、本周工作概览
2-3 句话总结本周整体工作重心，提炼主线，不列流水账。

## 二、主要工作事项

### 项目名称

- [x] **功能描述** — 做了什么，关键细节（完成）
- [~] **正在进行的事项** — 当前进度（进行中）
- [ ] **待跟进事项** — 下周继续（待跟进）

## 三、本周亮点
1-3 个最值得提的成果或突破

## 四、遇到的问题与解决方案
技术难点和解法（若无可省略）

## 五、下周计划
根据本周进展列出 3-5 条后续计划
```

**写作原则：**
- 从对话指令推断工作内容，理解意图后描述"做了什么"，不是抄指令
- git commit message 翻译成业务语言，不直接粘贴 `feat: xxx`
- 同一项目的多条对话合并成一段有逻辑的叙述
- 数据来源（Claude Code / Cursor）不必在周报中体现，用户只关心做了什么

## 可选：保存周报

生成完成后询问用户是否保存：

```bash
mkdir -p ~/Documents/weekly-reports
# 保存为 ~/Documents/weekly-reports/YYYY-MM-DD.md
```

---

## 数据不足时的处理

扫描到的对话少于 5 条时，说明本周 AI 工具使用较少，生成**半填充模板**：已知内容填入，空白部分留 `[待补充]` 占位符，方便用户手动完善。
