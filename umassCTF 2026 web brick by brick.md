## 题目类型

文件读取 / LFI

## 解题思路

这题首页本身只是一个普通维护页面，前端源码几乎没有有效信息。
 真正突破口在 `robots.txt`。

### 1. 先看 `robots.txt`

发现泄露了 3 个内部文档路径：

- `/internal-docs/assembly-guide.txt`
- `/internal-docs/it-onboarding.txt`
- `/internal-docs/q3-report.txt`

一开始直接访问这些路径会返回 400，但后面发现通过首页的参数读取方式可以正常拿到内容。

### 2. 从内部文档里拿到关键提示

最关键的是 `it-onboarding.txt`，里面提到：

- 内部文档门户支持 `?file=` 参数读取文件
- 管理员凭据相关信息在 web 根目录的 `config.php`

这一步基本已经把攻击方向点明了。

### 3. 利用 `?file=` 读取源码

测试：

```
/?file=internal-docs/assembly-guide.txt
```

成功读取文件内容，说明存在任意文件读取。

接着读取：

```
/?file=config.php
```

成功拿到 `config.php` 源码，从中得到：

- 后台路径：`/dashboard-admin.php`
- 用户名：`administrator`
- 系统仍在使用默认出厂凭据

### 4. 继续读取后台源码

再读取：

```
/?file=dashboard-admin.php
```

直接看到后台源码，里面写死了登录逻辑：

- 用户名：`administrator`
- 密码：`administrator`

同时源码中也直接定义了 flag。

------

## 最终结果

### 登录信息

- Username: `administrator`
- Password: `administrator`

### Flag

```
UMASS{4lw4ys_ch4ng3_d3f4ult_cr3d3nt14ls}
```

------

# 核心漏洞

这题本质上是：

## 任意文件读取

用户可以通过：

```
/?file=...
```

直接读取服务器上的文件内容，而且连 PHP 文件都是按源码输出，不是执行结果。

------

# 解题链路

```
robots.txt
→ internal-docs 文档
→ it-onboarding.txt 提示 ?file=
→ 读取 config.php
→ 得到后台路径和默认凭据信息
→ 读取 dashboard-admin.php
→ 拿到用户名、密码和 flag
```