# 对话增强插件 (Conversation Enhance)

围绕 **AI 与用户的对话历史** 提供增强能力：检索、回看、分支、改写、续写扩展、剪切板、提示词插入/覆盖。

> Power by serveryyswys · v1.4.0

变更记录见 [CHANGELOG.md](CHANGELOG.md)。

## 指令一览

| 指令 | 作用 |
|------|------|
| `/grep [user\|u\|ai\|a] ["-ai"\|"-rag"] "检索词" [页码]` | 跨对话检索轮次，支持子串 / AI / RAG 三种模式 |
| `/gettop` | 查看当前对话的轮数 |
| `/aicomment "要求"` | 让 AI 按要求复述或评论当前对话（调用一次 LLM） |
| `/show 轮次` | 原样回看某一轮：先发 user，再按 `show_delay_seconds` 间隔逐条发 AI |
| `/fork 轮次` | 把第 1~N 轮复制成新对话，标题 `原标题-分支` |
| `/rewrite` | 重发：让 AstrBot 官方链路重新生成当前版本的回复 |
| `/rewrite user\|u "旧文本" "新文本"` | 改写自己最后一条消息，并交给官方链路重新回答 |
| `/rewrite u -add "追加内容"` | 在自己最后一条消息末尾追加内容并重新生成 |
| `/rewrite ai\|a "旧文本" "新文本"` | 改写 AI 最后一条回复（仅修正记忆，不重新生成） |
| `/rewrite get` | 查看当前轮已重写几次、现在是第几版 |
| `/rewrite set n` | 切回第 n 次重写的版本（`0` 为原版） |
| `/rewrite view n` | 预览第 n 次重写版本的回复原文 |
| `/rewrite exai\|e [-序号] "旧文本" "新文本"` | 修改本轮某条续写扩展（默认最新一条） |
| `/rewrite_help` | 查看改写帮助 |
| `/aicontinue` | 让 AI 接着上一条回复继续输出（追加一条扩展） |
| `/aicontinue pop\|弹出` | 删除本轮最新的一条扩展 |
| `/aicontinue list\|列出 [页码]` | 查看本轮的扩展，每页 3 条 |
| `/aicontinue rewrite\|重写` | 重新生成最新一条扩展（无暂存，直接替换） |
| `/aicontinue_cancel` | 取消本轮的全部扩展 |
| `/clipboard set 内容` | 写入当前用户的剪切板 |
| `/clipboard sed\|替换 "旧" "新"` | 替换剪切板里的子串（语法同 `/rewrite`） |
| `/clipboard cover\|覆盖 "新内容"` | 完整覆盖剪切板 |
| `/clipboard add\|追加 "追加内容"` | 在剪切板末尾追加内容 |
| `/clipboard get` | 查看剪切板 |
| `/clipboard clear` | 清空剪切板 |
| `/showprompt` | 查看本用户/群已配置的提示词 |
| `/addprompt front\|f\|前 "内容"` | 在默认提示词**前**追加 |
| `/addprompt tail\|t\|后 "内容"` | 在默认提示词**后**追加 |
| `/coverprompt "内容"` | 覆盖默认提示词 |
| `/resetprompt` | 恢复默认提示词 |
| `/retitle` | 基于当前对话全部历史重新生成标题 |

## /grep

- **引号**用于让检索词包含空格、冒号、逗号等：`/grep u “第一句 第二句”`。
- **引号可嵌套**：只剥最外层一层，内层原样保留，例如 `“句子“引号内句子”，“不完整引号句”` → `句子“引号内句子”，“不完整引号句`。
- 支持中英文引号与直角引号；引号不成对时只去掉落单的一侧。
- 不带引号时按空白切分，末尾纯数字视为页码。
- 匹配前会压平空白，原文跨行也能命中。
- 输出按官方 `/history` 风格省略：每页 3 轮、单条 150 字、单条消息总量 600 字，防止触发平台风控。
- `/grep a` 只匹配 AI 侧，`/grep u` 只匹配用户侧。

### 语义检索

- `/grep u -ai "检索词"`：把候选轮次编号后交给 LLM，让它返回最相关的轮次编号数组，\
  最多展示 3 条，无分页；候选上限由 `grep_ai_max_rounds` / `grep_ai_max_chars` 控制。
- `/grep u -rag "检索词" [页码]`：用 AstrBot 中配置的嵌入模型做向量检索，\
  按余弦相似度排序并分页、显示相似度；可用 `rag_embedding_provider` 指定模型，留空取第一个。
- 两种模式都复用 `grep_permission` 的权限配置。

## /gettop

- 返回当前对话的轮数，便于配合 `/show`、`/fork` 使用；不需要额外配置。

## /aicomment

- `/aicomment "要求"`：取当前对话最近 `comment_max_rounds` 轮（默认 20），
  每段截断到 `comment_round_chars`（默认 300）字，连同要求一起交给模型，
  由它复述或评论这段对话；只调用一次 LLM，不写入对话历史。
- 要求支持中英文引号与直角引号，可含空格；不写要求时提示用法。
- 素材来自当前对话，`<system_reminder>` 等内部块会先被去掉。
- 权限走 `aicomment_permission`（群聊开关 + ID 黑白名单，默认群聊可用）。

## /show 与 /fork

- 轮次编号从 1 开始：一条 user 消息开始一轮，其后所有 assistant（含其间 tool 记录）都属于该轮。
- `/show` 不合并 AI 多条回复，也不发送工具调用内容；`/show` 会完整发送，不受 grep 的截断配置影响。
- 发送节奏：user 与 AI 之间、以及**多条 AI 消息之间**都按 `show_delay_seconds` 间隔等待，避免连发刷屏。
- `/fork` 是**复制**而非移动：原对话保持不变，创建后当前对话切换到新分支。

## /rewrite

- 默认仅私聊可用，群聊会被拦截（可用 `rewrite_permission.allow_group` 打开）。
- **两种生成链路**，由配置 `rewrite_mode` 选择：
  - `astrbot`（默认）：把历史截断到这一轮之前、替换 `event.message_str`，\
    交给 AstrBot 官方流程生成，能调用工具、继承人格与模型配置。
  - `plugin`：插件直接调用 `llm_generate` 生成，不经过 Agent，**不能调用工具**，\
    但不受 CmdMask 等插件的 `call_llm` 标记与官方调度条件影响。
- 官方链路模式下兼容 CmdMask 这类「把别名改写成指令」的插件：它们会调用\
  `should_call_llm(True)` 关闭默认 LLM 链路，`/rewrite` 发起前会复位该标记与唤醒状态。
- 每轮独立记录版本：原版为第 0 版，每次 `/rewrite u` 或 `/rewrite`（重发）都追加一版；\
  重发沿用当前版本的用户消息，只记录新回复，原版不会被覆盖；回复生成完成后写入该版本\
  （官方链路走 `on_llm_response`，插件链路直接回写）。
- `/rewrite get`：输出「当前已重写 n 次，现在是第 n 版」或「现在是原版」。
- `/rewrite set n`：把对话历史切回第 n 版（`0` 为原版）；`/rewrite view n` 只预览该版回复原文。
- `/rewrite ai` 只修正 AI 的记忆文本，不重新生成回复。
- 版本记录只做**内存暂存**（`RewriteRecord` 数据类 + `asyncio.Lock`，按会话 + 对话 ID 分开），\
  不落盘；参照「遗忘」插件：后台每 5 分钟清理超过 30 分钟未更新的记录，\
  下一条 LLM 请求开始时自动清掉上一轮暂存，`terminate` 时取消任务并清空；\
  进入新一轮后版本从 0 重新计数。
- 子串替换，重复出现多处时会要求提供更多特征文本。
- `/rewrite u|user -add "追加内容"`：在最后一条用户消息末尾追加内容再重新生成，仍算一个新版本。
- 不带引号时按空白切分：第一个词是旧文本，其余全部作为新文本（因此新文本可以含空格）；
  旧/新文本自身含空格时仍建议用引号或括号包裹。
- 文本含空格时用引号或括号包裹，两个参数需使用相同符号：
  `"文本"`、`'文本'`、`(文本)`、`“文本”`、`‘文本’`、`「文本」`、`『文本』`。
- 引号可嵌套，例如 `/rewrite u “他说“你好”然后走了” “新的句子”`。

## AI 续写扩展（/aicontinue）

- 开关：`aicontinue_permission.enabled`，**默认关闭**；关闭时指令与 `/rewrite exai` 都提示未开启，
  也不会改动对话历史。
- `/aicontinue`：以当前历史为上下文让模型接着上一条回复继续写，生成的内容作为一条
  **assistant 消息追加到本轮末尾**，后续对话、`/show`、`/grep`、`/fork` 都会带上。
- 扩展按「栈」管理：`pop` 弹出最新一条，`list` 分页查看（复用 `page_size`，
  每条按 `max_chars` 截断、整条消息按 `max_total_chars` 截断），`/aicontinue_cancel`
  清空本轮全部扩展。
- `/aicontinue rewrite` 直接替换最新一条（没有暂存机制）；`/rewrite exai [-序号] "旧" "新"`
  用子串替换修改指定的一条扩展，序号从 1 开始，省略或写 0 表示最新一条。
- 上限由 `aicontinue_max` 控制，默认 3，填 0 表示不限制。
- 记录存放在 `data/plugin_data/astrbot_plugin_conversation_enhance/aicontinue.json`，
  按「对话 ID + 轮次号」记录，并用用户消息与原始回复的摘要做校验：
  - 原始回复被其他插件（如撤回）改动而扩展还在时，只覆盖校验值，扩展继续可用；
  - 撤回导致更早轮次被删、轮次号平移时，用用户消息摘要兜底找回原记录。
- 与 `/rewrite` 协同：每一版重写都有自己的扩展栈，`/rewrite set n` 切到哪一版就恢复
  那一版的扩展；新生成的版本从空扩展开始。`/fork` 会把前 N 轮的扩展记录一起复制到分支。
- 扩展不会把工具调用算成新的一轮：轮次仍按 user 消息切分，基础回复只取带正文的
  assistant 消息。

## 剪切板（/clipboard）

- 配置：`clipboard_enabled`（默认开启）、`clipboard_prefix` / `clipboard_suffix`
  （占位符前后缀，默认 `{{` / `}}`）、`clipboard_max_chars`（`/clipboard get` 展示上限）。
- `/clipboard set 内容` 写入、`/clipboard get` 查看、`/clipboard clear` 清空；
  另有 `/clipboard sed|替换 "旧" "新"`（子串替换，重复命中会要求消歧）、
  `/clipboard cover|覆盖 "新内容"`（整体覆盖）、`/clipboard add|追加 "追加内容"`（末尾追加）。
  按「会话 + 发送者」隔离，群聊里不会串到别人。
- 占位符：`前缀 + PASTE|粘贴|P + 后缀`，例如默认配置下 `{{PASTE}}`、`{{粘贴}}`、`{{P}}`。
- 拦截方式：注册全类型消息监听（priority 1000），在指令与 LLM 链路之前改写
  `message_str` 与消息链文本；只替换占位符，不改其他内容、不中断事件。
- `/rewrite u "旧文本" "{{P}}"` 这类任意指令参数同样会先替换再解析。
- 前后缀可以设为同一个，但容易和正文撞车，建议前后缀使用不同的符号组合。
- 剪切板为空时保留占位符原文并记日志，不打断消息处理。
- `/clipboard` 不带参数（或参数写法错误）时输出帮助，末尾按当前配置回显占位符，
  例如 `当前占位符：{{PASTE}}（等同 {{粘贴}}、{{P}}，忽略大小写）`；前后缀为空时提示未启用。

## 提示词插入/覆盖

面向不满足平台默认提示词的人，作用域是**单个用户或群**（按 `platform:消息类型:会话ID` 区分）。

- `/addprompt f|front|前|头|头部 "内容"`：插在默认提示词之前；\
  `/addprompt t|tail|后|尾|尾巴|末尾 "内容"`：插在默认提示词之后。\
  多次追加会按顺序拼接，方向不变。
- `/coverprompt "内容"`：用该内容替换默认提示词；与前后追加同时存在时，\
  最终为「头部追加 + 覆盖内容 + 尾部追加」。
- `/resetprompt`：删除本作用域的配置，恢复默认。
- `/showprompt`：展示本作用域已配置的覆盖/头部/尾部内容（预览长度受 `prompt_preview_chars` 限制）。
- 内容引号支持半角/全角，且可嵌套，与 `/grep`、`/rewrite` 一致。
- 注入时机是 AstrBot 的 `on_llm_request` 钩子，直接改写 `req.system_prompt`；\
  `/rewrite` 的改写与重发也走官方请求，因此同样会带上本作用域的提示词。\
  配置存放于 `data/plugin_data/astrbot_plugin_conversation_enhance/prompts.json`。
- 该功能**默认关闭**，需打开 `prompt_permission.enabled`；关闭时指令提示未开启，\
  也不改动任何 LLM 请求。

## 自动会话标题

- 开关：`title_enabled`，默认关闭（会额外调用 LLM，产生 token 开支）。
- 自动触发：LLM 响应完成时（`on_llm_response`）检查当前对话，如果历史里还没有任何轮次\
  （说明这是第一轮）、对话也还没有标题，就用「本条用户消息 + 本条回复」生成标题写回。
- `/retitle`：按当前对话的**全部**历史重新生成标题，覆盖已有标题。
- 标题会清理引号、结尾标点、换行并按 `title_max_chars`（默认 20 字）截断。
- 生成时只取最近 10 轮、每段 300 字作为上下文，避免标题请求本身消耗过多 token。

## 配置项

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `page_size` | int | 3 | `/grep` 每页轮次数 |
| `max_chars` | int | 150 | `/grep` 每条内容截断字数 |
| `max_total_chars` | int | 600 | `/grep` 单条消息总字数上限，0 = 不限制 |
| `grep_ai_max_rounds` | int | 100 | `/grep -ai` 候选轮次上限 |
| `grep_ai_max_chars` | int | 12000 | `/grep -ai` 候选内容总字数上限，0 = 不限制 |
| `rag_round_chars` | int | 500 | `/grep -rag` 每轮参与向量计算的字数 |
| `rag_embedding_provider` | string | 空 | 指定嵌入模型 Provider ID，留空取第一个 |
| `show_delay_seconds` | int | 10 | `/show` 中 user 与 AI、以及多条 AI 消息之间的间隔 |
| `comment_max_rounds` | int | 20 | `/aicomment` 送给模型的最近轮次数 |
| `comment_round_chars` | int | 300 | `/aicomment` 每轮内容截断字数 |
| `grep_scope` | string | all | `all` = 当前会话下所有对话；`current` = 仅当前对话 |
| `strip_system_reminder` | bool | true | 展示时去掉 `<system_reminder>` 块 |
| `allow_modify_assistant` | bool | true | 是否允许 `/rewrite ai` |
| `rewrite_mode` | string | astrbot | `/rewrite` 生成链路：`astrbot` 官方链路（可调用工具）/ `plugin` 插件内置流水线（不调用工具） |
| `aicontinue_max` | int | 3 | `/aicontinue` 本轮最多扩展条数，0 = 不限制 |
| `clipboard_enabled` | bool | true | 是否启用剪切板占位符替换 |
| `clipboard_prefix` | string | `{{` | 占位符前缀（建议与后缀不同） |
| `clipboard_suffix` | string | `}}` | 占位符后缀 |
| `clipboard_max_chars` | int | 2000 | `/clipboard get` 展示上限 |
| `prompt_preview_chars` | int | 200 | `/showprompt` 每条内容的预览字数 |
| `title_enabled` | bool | false | 自动标题与 `/retitle` 总开关 |
| `title_max_chars` | int | 20 | 标题字数上限 |

## 会话黑白名单

比 AstrBot 内置平台白名单更细的一层：在 **LLM 请求发出前** 按会话 UMO 判断，命中拦截就直接终止本次事件传播。

- 配置项 `session_filter`：`enabled`（默认 `false`）、`mode`（`blacklist` / `whitelist` / `off`）、
  `ids`（UMO 列表）、`reason`（返回给用户的理由，支持 `{umo}` 占位）。
- 判定：黑名单模式下 UMO 命中才拦截；白名单模式下 UMO 不在名单里就拦截。
- `ids` 支持通配符：`default:FriendMessage:123456`、`default:GroupMessage:*`、
  `*.GroupMessage:987654321` 都可用。
- 钩子是 `on_waiting_llm_request`（构建请求之前）：拦截时先发送 `reason`，再 `stop_event()`，
  AstrBot 会跳过本次 LLM 请求，也不会写入对话历史。
- 指令同样受拦截：所有指令外层都有统一守卫，被拦截的会话调用 `/grep`、`/show`、`/gettop`
  等任意指令时只返回 `reason`，不会执行指令逻辑（也不消耗配额）。

## 权限配置

每个指令/功能独立配置（`grep_permission` / `show_permission` / `fork_permission` / `rewrite_permission` / `aicomment_permission` / `aicontinue_permission` / `prompt_permission` / `title_auto_permission` / `title_retitle_permission`）：

| 字段 | 说明 |
|------|------|
| `enabled` | 仅 `prompt_permission` 与 `aicontinue_permission` 有：功能总开关，默认 `false` |
| `allow_group` | 是否允许在群聊中使用；`/rewrite`、提示词功能、标题功能默认 `false`，其余默认 `true` |
| `mode` | `off` 不限制 / `whitelist` 仅名单内可用 / `blacklist` 名单内禁用，同一指令只能选一种 |
| `rate_enabled` | 使用指令时间流动控制（配额），默认 `false` |
| `rate_limit_minutes` | 配额窗口，单位分钟，默认 1 |
| `rate_limit_count` | 窗口内允许次数，默认 5 |
| `ids` | 名单内容，可填发送者 ID、会话 UMO 或群号，命中任一即算在名单内 |

判定顺序：先看群聊开关（群聊被禁用时静默忽略，避免刷屏），再按名单放行或拒绝（拒绝时回复「没有使用 xxx 的权限」）。

### 配额（时间流动控制）

- 打开某个权限组的 `rate_enabled` 后，该指令按「每 `rate_limit_minutes` 分钟最多 `rate_limit_count` 次」限制。
- 作用域是**单个用户或单个群**：群聊按群号计，私聊按发送者 ID 计，不同指令各自独立计数。
- 时间戳用 UNIX 时间做**滑动窗口**判断：只统计落在窗口内的记录，超限时回复还需等待的秒数。
- 记录**懒加载**：首次用到时才读取 `data/plugin_data/astrbot_plugin_conversation_enhance/quotas.json`，
  没有记录文件时不产生任何写盘。
- **时序**：先检查窗口 → 未超限才执行指令 → 指令成功后才把当前时间戳追加并落盘；
  失败、用法提示、功能未开启的请求不会消耗配额。

## 兼容性

- AstrBot >= 4.16。插件只使用 AstrBot 公共 API（事件、对话管理、LLM 调用），不依赖任何平台适配器内部接口，理论上可在 aiocqhttp / QQ 官方 / Telegram 等平台通用；`[MSG_ID:...]` 清理只对 QQ 适配器注入的标记生效，其他平台是无副作用的空操作。
- 修改后需重载插件或重启 AstrBot 才生效。
- 本项目基于 Apache License 2.0 开源，详见 `LICENSE`。
