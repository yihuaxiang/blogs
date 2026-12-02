---
title: Cookie 安全属性与会话边界：从浏览器发送规则到登录态轮换
date: 2026-12-02 03:00:55
tags:
  - Web 安全
  - HTTP
  - 会话管理
categories:
  - 工程实践
---

![安全 Web 会话示意图](/images/cookie-security-session-boundaries/cover.jpeg)

Cookie 看起来只是浏览器保存的一小段键值，却决定了登录态会被发送到哪里、能否被脚本读取，以及跨站请求会不会携带它。把属性写全只是起点，更重要的是先定义会话边界，再让浏览器和服务端共同执行这条边界。

<!-- more -->

## 先分清 Cookie 的三种职责

一个登录 Cookie 通常同时承担三件事：标识会话、限制发送范围、承载失效策略。不要把它当作“加密后的用户信息”。浏览器会自动附带 Cookie，服务端必须把其中的随机标识映射到服务端会话或短期凭证；敏感权限、角色和撤销状态仍应由服务端控制。

| 属性 | 解决的问题 | 常见取值与边界 |
| --- | --- | --- |
| `Secure` | 防止明文 HTTP 发送 | 仅在 HTTPS 请求中发送；本地开发也应尽量使用 HTTPS |
| `HttpOnly` | 降低脚本窃取风险 | 禁止 JavaScript 通过 `document.cookie` 读取，不等于防住 XSS |
| `SameSite` | 限制跨站携带 | 优先 `Lax`；需要跨站嵌入时用 `None; Secure` |
| `Domain` | 限制主机范围 | 默认是 host-only；不要为了“方便共享”扩大到父域 |
| `Path` | 限制 URL 路径 | 只影响发送匹配，不是访问控制，通常使用 `/` |
| `Max-Age` / `Expires` | 控制生命周期 | 会话 Cookie 也应有服务端失效和轮换策略 |

![Cookie 属性分层示意图](/images/cookie-security-session-boundaries/attributes.jpeg)

## 一份可审计的 Set-Cookie

登录成功后，服务端可以返回如下响应头：

```http
Set-Cookie: __Host-session=RANDOM_OPAQUE_ID; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=1800
```

`__Host-` 前缀要求使用 `Secure`、`Path=/` 且不能设置 `Domain`，适合不需要跨子域共享的主站会话。值应是不可预测的随机标识，而不是用户 ID、邮箱或可枚举的自包含 JSON。若业务确实需要跨子域共享，必须明确哪些子域可信，再单独评估 `Domain=example.com` 带来的扩大暴露面。

`SameSite=Lax` 通常允许用户从外站点击链接进入站点时携带 Cookie，同时限制多数跨站 POST。它不能替代 CSRF 令牌：浏览器兼容差异、顶级导航和业务接口设计都可能留下边界。修改数据的请求仍应校验 CSRF 令牌，并检查 `Origin` 或可信的 `Referer`。

## 会话建立、轮换与注销

登录前后的会话标识必须轮换，避免攻击者先写入一个已知 ID，再等待用户登录形成会话固定攻击。伪代码可以表达这个顺序：

```python
def login(request):
    user = verify_password(request.form["name"], request.form["password"])
    if not user:
        return error(401)

    old_sid = request.cookies.get("__Host-session")
    session_store.delete(old_sid)       # 使登录前会话失效
    sid = random_urlsafe(32)
    session_store.create(sid, user_id=user.id, idle_ttl=1800)
    return response(headers={
        "Set-Cookie": f"__Host-session={sid}; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=1800"
    })
```

注销时要同时删除服务端记录和浏览器 Cookie，不能只返回一个空值。密码修改、提升权限、绑定新设备等高风险操作也应触发轮换。空值删除时，`Path` 和 `Domain` 必须与原 Cookie 匹配：

```http
Set-Cookie: __Host-session=; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=0
```

![会话轮换与过期示意图](/images/cookie-security-session-boundaries/rotation.jpeg)

## 上线前的验证清单

先用浏览器开发者工具检查登录、刷新、跨站跳转和注销四条路径，再用自动化测试断言响应头。重点检查：生产环境没有缺失 `Secure` 或 `HttpOnly`；Cookie 不包含可直接修改的权限字段；服务端能撤销被盗会话；空闲超时与绝对超时都可验证；多实例部署使用共享会话存储或明确的粘性策略；反向代理不会覆盖或丢弃 `Set-Cookie`。

最后，把 Cookie 策略写成代码评审模板：谁设置、在哪些主机发送、何时轮换、如何撤销、哪类请求需要 CSRF 校验。这样安全属性不再是上线前临时补上的字符串，而是会话生命周期的一部分。
