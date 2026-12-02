# JD Cookie Sync for Surge / Quantumult X / Stash

自动抓取京东 APP 的 Cookie 并同步到青龙面板，实现京东 Cookie 的自动化管理。支持 Surge、Quantumult X 与 Stash。

> 这是 `Hurpods/jd_surge` 个人 fork，仅自用，不保证与原始项目同步。

## ✨ 功能特性

- 🚀 **自动抓取** - 打开京东 APP 自动抓取最新 Cookie
- 🔄 **智能同步** - 自动同步到青龙面板环境变量，并调用启用接口确保变量处于启用状态
- 🧠 **按需同步** - Cookie 未变化时只打日志，不访问青龙；变化才写入并启用
- 👥 **多账号支持** - 自动识别并管理多个京东账号
- 🔐 **安全可靠** - Cookie 本地缓存，敏感信息仅保存在你的设备和青龙面板中

## 📋 前置要求

- iOS 设备已安装 [Surge](https://nssurge.com/) / [Quantumult X](https://apps.apple.com/app/quantumult-x/id1443988620) / [Stash](https://stash.wiki/)
- 已部署 [青龙面板](https://github.com/whyour/qinglong)
- 代理工具已配置并信任 MITM 证书

## 🚀 安装步骤

### 1. 安装模块 / 覆写

#### 安装主配置（必选）

**Surge**：在 Surge 中添加以下模块：

```
https://raw.githubusercontent.com/Hurpods/jd_surge/main/jd_cookie_sync.sgmodule
```

**Quantumult X**：在 `[rewrite_remote]` 中添加以下 snippet：

```
[rewrite_remote]

https://raw.githubusercontent.com/Hurpods/jd_surge/main/jd_cookie_sync.snippet, tag=自动同步京东cookie(qinglong), update-interval=86400, enabled=true
```

**Stash**：在 Stash → 配置 → 覆写 → 添加覆写，填入：

```
https://raw.githubusercontent.com/Hurpods/jd_surge/main/jd_cookie_sync.stoverride
```

Stash 安装时会弹出参数表单，直接填写青龙地址、Client ID、Client Secret 即可，无需手动执行脚本写存储（详见下一步）。

#### 安装配置面板（可选）

**Surge**：如需在 Surge 面板中查看配置状态，可安装配置面板模块：

```
https://raw.githubusercontent.com/Hurpods/jd_surge/main/config_panel.sgmodule
```

**Quantumult X**：在 `[task_local]` 中添加：

```
[task_local]

#可进入 设置 -> HTTP请求，在请求列表中手动执行
#如需定时执行，可在设置好时间后，将enabled设置为true

#查看配置信息和状态
0 0 * * * https://raw.githubusercontent.com/Hurpods/jd_surge/refs/heads/main/Scripts/QuantumultX/smart_check.js, tag=smart-check, enabled=false
# [!慎点!] 删除青龙相关配置参数(ql_url、ql_client_id、ql_client_secret)，清理后需重新配置
0 0 * * * https://raw.githubusercontent.com/Hurpods/jd_surge/refs/heads/main/Scripts/QuantumultX/clear.js, tag=清理青龙配置参数, enabled=false

```

### 2. 配置青龙面板信息

#### Surge / Quantumult X

在 Surge App 中：

1. 点击底部 **"工具"** 标签
2. 选择 **"脚本"** → **"编辑器"**
3. 在编辑器中输入以下代码并执行：

**示例：**

```javascript
// Surge
$persistentStore.write('http://192.168.1.100:5700', 'ql_url');
$persistentStore.write('abc123', 'ql_client_id');
$persistentStore.write('xyz789', 'ql_client_secret');

$done()
```

在 Quantumult X 中：

1. 点击底部 **"构造请求"** 按钮或点击右下角 **"风车"** 按钮进入设置页面，打开 **"HTTP请求"**
2. 点击 **"右下角按钮"** → **"编辑器"**
3. 在编辑器中输入以下代码并执行：

**示例：**

```javascript
// Quantumult X
$prefs.setValueForKey('http://192.168.1.100:5700', 'ql_url');
$prefs.setValueForKey('abc123', 'ql_client_id');
$prefs.setValueForKey('xyz789', 'ql_client_secret');

$done()
```

#### Stash

无需手写代码：安装 `jd_cookie_sync.stoverride` 时填写参数即可。之后可在 **Stash → 配置 → 覆写 → JD Cookie Sync → 参数** 中修改：

- `ql_url`: 青龙面板地址
- `ql_client_id` / `ql_client_secret`: 青龙应用凭证
- `strip_app_open`: 是否去掉 `pt_key` 的 `app_open` 前缀

主脚本首次运行后会把覆写参数镜像到 `$persistentStore`。

**参数说明：**

- `ql_url`: 青龙面板地址（如：`http://192.168.1.100:5700` 或 `https://ql.example.com`）
- `ql_client_id`: 青龙应用的 Client ID
- `ql_client_secret`: 青龙应用的 Client Secret


### 3. 获取 Cookie

打开京东 APP，随意浏览商品或进入"我的"页面，脚本会自动抓取 Cookie 并同步到青龙面板。

首次同步成功后会收到通知：

```
✅ 同步成功
账号: your_jd_account
已同步到青龙面板
```

## 🔑 获取青龙应用凭证

1. 登录青龙面板
2. 进入 **"系统设置"** → **"应用设置"**
3. 点击 **"新建应用"**
4. 输入应用名称（如：`Surge`），选择权限（需要 **环境变量** 权限）
5. 保存后获得 `Client ID` 和 `Client Secret`

## ⚙️ 可选配置

### 去掉 pt_key 的 app_open 前缀（可选）

2026-09 起京东给 `pt_key` 加了 `app_open` 渠道前缀（`pt_key=app_openAAJqskN7...`）。

**默认不做任何处理**——抓到的原值就是京东服务器刚刚接受过的完整凭证，直接同步过去最稳妥。

如果你的签到脚本只认 `AAJ` 开头的经典格式，可以设置开关去掉前缀：

```javascript
// Surge
$persistentStore.write('true', 'jd_strip_app_open');

$done()

// Quantumult X
$prefs.setValueForKey('true', 'jd_strip_app_open');

$done()
```

Stash 用户把覆写参数里的 `strip_app_open` 开关打开即可。

### 清除配置

如需清除所有配置：

```javascript
// Surge
$persistentStore.write('', 'ql_url');
$persistentStore.write('', 'ql_client_id');
$persistentStore.write('', 'ql_client_secret');

$done()

// Quantumult X
$prefs.setValueForKey('', 'ql_url');
$prefs.setValueForKey('', 'ql_client_id');
$prefs.setValueForKey('', 'ql_client_secret');

$done()
```

Stash 用户删除对应覆写即可；覆写仍启用时，参数会持续覆盖持久化存储中的旧值。

## 📱 使用配置面板（可选）

如果安装了 `config_panel.sgmodule`，可在 Surge 面板中：

- **查看配置状态** - 显示当前配置信息
- **配置向导** - 查看配置步骤说明
- **检查连接** - 检查青龙面板连接是否正常

## 🔍 常见问题

### 为什么没有同步？

按顺序排查：

1. **规则有没有命中** —— 这是最重要的一步。QX 打开 **设置 → 重写 → 规则**，点开 `自动同步京东cookie(qinglong)`，看命中数。命中数为 0 说明请求根本没进来，跟青龙配置无关。Stash 没有命中计数，直接看脚本日志里有没有 `[JD Cookie Sync]` 的输出。
2. **改写脚本能不能下载下来** —— 本仓库的脚本通过 `raw.githubusercontent.com` 远程加载。网络不通或该域名不可达时，规则会静默失效且没有任何报错。可以先把 `jd_cookie_sync.js` 另存为本地文件，改写规则改用本地路径验证。
3. **Cookie 是否真的变化了** —— 脚本只在 Cookie 值变化时同步；没变化时只打一行 `-> Cookie 未变化`，不会访问青龙。这是正常行为。如果青龙里的值被手动删除或修改，重新登录京东、或等 Cookie 自然变化后才会再次写入。
4. **配置是否写进了正确的存储** —— QX 用的是 `$prefs`，Surge 用的是 `$persistentStore`，两者互不相通。配错地方会导致脚本读不到 `ql_url`。Stash 默认使用覆写参数，脚本会把它镜像到 `$persistentStore`。
5. 确认已启用 MITM 并信任证书，否则 `api.m.jd.com` 的 HTTPS 请求不会被解密拦截。Stash 需要在「MitM」中信任证书并启用 `http.mitm`（覆写已自动添加）。
6. 查看 Surge / QX / Stash 日志中是否有错误信息。

> 💡 如果不想逐条排查，可以把仓库里的 `diag_qx.js` 在 QX「设置 → HTTP 请求 → 编辑器」里直接运行，它会一次性检查脚本能否下载、青龙地址能否连通、当前配置是否完整，并用通知回报结果。

### Cookie 多久更新一次？

没有固定周期。京东 App 发来的 Cookie 值一旦变化，下一次匹配请求就会立即同步；值没变化时脚本只打日志，不会重复写入青龙。

### 为什么青龙里的 Cookie 会提示过期？

京东 App 启动时会连续发多个 `startup` 请求，并可能轮换 `pt_key`，较早的 token 可能很快失效。脚本会把短时间内的捕获合并，等待约 1.5 秒后同步**最新**的那份，而不是先到的旧 token。

如果下游脚本只认 `AAJ` 开头的经典格式，可在覆写参数中打开 `strip_app_open`，去掉 `app_open` 前缀再试。

### 什么时候会收到「同步成功」通知？

只有脚本真正向青龙新增了一条 `JD_COOKIE` 并启用成功时才会发送通知（首次同步，或 Cookie 发生变化）。以下情况不会发送“同步成功”：

- Cookie 与上次成功同步的值相同（脚本直接跳过）
- 青龙里已存在完全相同的 Cookie 值（无需更新）
- 新增或启用失败时会发送「同步失败」通知

### 支持多账号吗？

支持。脚本会自动识别不同的京东账号（`pt_pin`），并分别管理。注意青龙面板中所有账号统一写入 `JD_COOKIE`，脚本按 `pt_pin` 区分账号、清理重复行。

### 如何查看同步日志？

每个请求只输出一行结果，例如 `-> Cookie 未变化`、`-> Cookie 同步成功`。

- **Surge**：**首页** → **最近请求** → 找到 `api.m.jd.com` 的请求 → 查看日志
- **Quantumult X**：**设置 → 重写 → 规则** 或 **设置 → HTTP 请求 → 日志**
- **Stash**：**日志 → 脚本日志**，搜索 `->`

## 🛡️ 隐私与安全

- Cookie 仅存储在本地代理工具的持久化存储（Surge / Stash 的 `$persistentStore`、QX 的 `$prefs`）和您的青龙面板中
- 不会上传到任何第三方服务器
- 建议使用 HTTPS 连接青龙面板
- 定期确认 Cookie 仍然有效

## 📄 License

MIT License

## 🙏 致谢

感谢所有为京东自动化脚本做出贡献的开发者。

---

个人自用 fork，不处理 Issue / Pull Request。

