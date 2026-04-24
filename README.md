# Google Workspace 集成（google-workspace）

用于通过 Google Docs、Sheets、Slides 和 Drive API 读取、搜索、导出或更新 Google Workspace 文件。这个 skill 适合处理 Google 文档型资产，而不是让用户手动复制粘贴内容。

## 核心能力

- 读取 Google Docs、Sheets、Slides 和 Drive 文件内容或元数据。
- 根据文件链接自动提取文件 ID，并调用最小必要 API 完成任务。
- 支持导出为 PDF、XLSX、PPTX 等格式。
- 支持 OAuth 2.0 桌面应用授权，也支持 Service Account 方式。
- 在访问失败时区分是“认证没配好”还是“文件没共享给当前账号”。

## 适用场景

- 用户给出 Google Docs / Sheets / Slides 链接，希望读取、总结、检索或导出内容。
- 需要批量读写表格、读取文档正文、替换 Slides 文本或搜索 Drive 文件。
- 其他 skill 需要先读取 Google 文件作为输入，例如 `brd-analyzer`、`google-calendar-meeting`、`data-analysis-advisor`。
- 用户需要在新机器上完成 Google 账号授权配置，并验证本地环境是否已经配通。

## 不适用场景

- 用户只是想搜索 Confluence 或 Jira 内部文档，此时更适合对应的专用 skill。
- 当前机器没有任何 Google API 凭据，也无法完成浏览器授权。
- 目标文件并未共享给当前 Google 账号，而用户又无法补共享权限。

## 输入与前置条件

- 输入优先级：`Google 文件链接` > `文件 ID` > `文件名 / Drive 搜索条件`。
- 本地至少需要以下其中一种认证方式：
  - OAuth 2.0：`~/.config/google/client_secret.json` + `~/.config/google/oauth_token.json`
  - Service Account：服务账号 JSON key
- 依赖 Python 包：

```bash
pip3 install google-api-python-client google-auth google-auth-httplib2 google-auth-oauthlib
```

- 常见本地文件路径如下：

```text
~/.config/google/client_secret.json
~/.config/google/oauth_token.json
```

## 使用方式

### 推荐指令

```text
帮我读取这个 Google Doc 并总结重点：https://docs.google.com/document/d/...
```

```text
帮我看一下这个 Google Sheet 里的字段结构：https://docs.google.com/spreadsheets/d/...
```

```text
请从 Drive 里搜索名称包含 "BRD" 的文件，并告诉我最相关的几个。
```

### 建议同时提供的信息

- 你要操作的文件类型：Docs / Sheets / Slides / Drive
- 目标动作：读取、搜索、导出、更新、追加或替换
- 文件链接或文件 ID
- 如果是更新操作，建议提供更明确的目标范围和修改内容

## Google 账户授权配置

下面这套是最常见、最推荐的本机授权方式：`OAuth 2.0 Desktop App`

### 第一步：创建 Google Cloud 项目

1. 打开 [Google Cloud Console](https://console.cloud.google.com/)
2. 点击顶部项目选择器
3. 选择 `New Project`
4. 填写项目名称并创建

### 第二步：启用所需 API

进入当前项目后，依次启用以下 API：

- Google Docs API
- Google Sheets API
- Google Slides API
- Google Drive API

路径：

```text
Google Cloud Console -> APIs & Services -> Library
```

### 第三步：配置 OAuth Consent Screen

1. 打开：

```text
Google Cloud Console -> APIs & Services -> OAuth consent screen
```

2. 选择用户类型：
   - 自己个人使用：`External`
   - 公司内部 Google Workspace 环境且只给内部账号使用：可选 `Internal`
3. 填写基础信息：
   - App name
   - User support email
   - Developer contact email
4. 保存即可

说明：
- 个人自用或内部小范围使用时，不需要把应用做正式发布审核。
- 如果看到 `This app isn't verified`，通常是正常现象，属于你自己创建但未公开审核的应用。

### 第四步：创建 OAuth 2.0 Desktop 凭据

1. 打开：

```text
Google Cloud Console -> APIs & Services -> Credentials
```

2. 点击：

```text
+ Create Credentials -> OAuth client ID
```

3. Application type 选择：

```text
Desktop app
```

4. 创建后下载 JSON 文件

### 第五步：保存本地凭据文件

把下载到本机的 OAuth 凭据保存为：

```bash
mkdir -p ~/.config/google
mv ~/Downloads/client_secret_*.json ~/.config/google/client_secret.json
chmod 600 ~/.config/google/client_secret.json
```

最终目标文件：

```text
~/.config/google/client_secret.json
```

### 第六步：首次授权获取 token

首次授权时需要浏览器登录你的 Google 账号并确认授权。  
完成后，token 通常会保存在：

```text
~/.config/google/oauth_token.json
```

如果你的环境里已经有现成的 `auth.py` 或其他 helper script，优先复用它。  
例如一些已有脚本环境会使用：

```bash
python3 ~/.claude/skills/google-workspace/scripts/auth.py
```

如果当前环境没有现成脚本，也可以自己用一次性的 Python 授权脚本完成 OAuth 流程，关键是最终要拿到：

```text
~/.config/google/oauth_token.json
```

### 第七步：验证授权是否成功

检查两个核心文件是否都存在：

```bash
ls -la ~/.config/google/client_secret.json
ls -la ~/.config/google/oauth_token.json
```

如果两者都存在，通常说明本地 OAuth 已完成。

## Service Account（备选方式）

如果是服务器、自动化任务或无需人工登录浏览器的场景，也可以用 Service Account：

1. 在 Google Cloud Console 创建 Service Account
2. 下载 JSON key
3. 保存到本地，例如：

```text
~/.config/google/service-account.json
```

4. 把 Service Account 的 `client_email` 添加为目标文件的共享对象

这种方式适合自动化，但不适合读取“只共享给你个人账号、未共享给服务账号”的文件。

## 工作流程

1. 从用户提供的链接中提取文件 ID，并识别文件类型。
2. 判断当前任务需要 Docs、Sheets、Slides 还是 Drive API。
3. 优先使用最小必要权限与最小必要接口完成读取或更新。
4. 如遇失败，先判断是 OAuth/token 问题，还是文件分享权限问题。
5. 以用户可直接理解的方式返回结果，而不是原始 API 响应。

## 输出结果

- `直接结果`：文档内容、表格数据、搜索结果或导出结果。
- `结构化摘要`：当用户要求总结、提炼、比对时，输出整理后的中文结论。
- `权限判断`：若失败，应明确说明是认证失败、scope 不足，还是文件未共享。
- `后续动作建议`：例如需要重新授权、补 scope、或让文件 owner 补共享权限。

## 目录说明

- `SKILL.md`：skill 的触发条件、前置依赖和通用使用规则。
- `README.md`：当前这份面向使用者的能力、授权与使用说明。

## 注意事项

- `401 / invalid_grant`：通常是 token 失效、撤销，或本地 token 文件不可用，需要重新授权。
- `403 insufficientPermissions`：通常是 scope 不够，需要重新以更高 scope 授权。
- `403 Forbidden`：通常不是 OAuth 本身出错，而是目标文件没有共享给当前账号。
- `404 Not Found`：优先检查文件 ID 是否提取错误。
- 不要把“有 token”误判成“有文件权限”；Google 文件访问还取决于共享设置。
