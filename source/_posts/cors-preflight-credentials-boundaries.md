---
title: CORS 别只加一个星号：预检、凭证与来源白名单的工程清单
date: 2026-12-15 03:02:25
tags:
  - HTTP
  - 浏览器安全
  - 跨域
  - Web
categories:
  - 工程实践
---

![浏览器与 API 服务之间的跨域边界检查](/images/cors-preflight-credentials-boundaries/cover.jpeg)

“本地能跑，部署后接口全红”、`No 'Access-Control-Allow-Origin' header`、带 Cookie 的请求突然 401……跨域问题往往不是“加个 `*`”就能解决。CORS 是一套由浏览器执行的响应授权协议：服务器只负责声明策略，真正决定放不放行的是浏览器。理解预检与凭证这两条支路，才能把配置写对。

<!-- more -->

## 先分清：CORS 是放宽，不是防护

同源策略默认阻止脚本读取跨源响应。CORS 让服务器可以声明“哪些源可以读我”。这里有两个常见误解：

- CORS 不阻止请求**发出**。简单请求照样到达服务器，也照样带 Cookie；被阻止的是**读取响应**。
- 因此“把 CORS 配严”不能替代 CSRF 防护，反过来“放开 CORS”也不等于放弃同源保护。

## 简单请求与预检

浏览器把请求分成两类。满足下列条件的是简单请求，直接发出，只校验响应头：

| 条件 | 允许范围 |
| --- | --- |
| 方法 | `GET`、`HEAD`、`POST` |
| 请求头 | 仅安全列表，如 `Accept`、`Accept-Language` |
| `Content-Type` | `text/plain`、`multipart/form-data`、`application/x-www-form-urlencoded` |

只要用了 `PUT`、自定义头（如 `Authorization` 或 `X-Request-Id`），或 `Content-Type: application/json`，浏览器就会先发一个 `OPTIONS` 预检：

```http
OPTIONS /api/orders HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type, authorization
```

服务端必须正确应答，否则真正的请求根本不会发出：

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 600
Vary: Origin
```

工程上最容易踩的坑是：预检请求**不带 Cookie，也不带 Authorization**。如果网关把 `OPTIONS` 当成需要登录的普通请求，预检直接 401，浏览器只会报一个含糊的 CORS 错误。务必让 `OPTIONS` 在鉴权中间件之前被处理。`Access-Control-Max-Age` 决定预检结果缓存多久，能显著减少往返，但改动权限策略后旧缓存仍会生效一段时间。

## 凭证模式：星号在这里失效

当请求带 Cookie、`Authorization` 或 TLS 客户端证书时（前端需 `credentials: 'include'`），规则会收紧：

- `Access-Control-Allow-Origin` **不能是 `*`**，必须回显具体的 `Origin`；
- 必须返回 `Access-Control-Allow-Credentials: true`；
- `Allow-Headers` 与 `Allow-Methods` 也不接受通配符。

![带凭证请求时通配符被拒绝](/images/cors-preflight-credentials-boundaries/credentials-wildcard.jpeg)

还有一个隐蔽的缓存问题：如果同一 URL 对不同 `Origin` 返回不同的 `Access-Control-Allow-Origin`，却忘了 `Vary: Origin`，CDN 或浏览器缓存可能把 A 站点的授权响应发给 B 站点。正确做法是回显白名单内的来源，而不是无脑回显任意 `Origin`：

```js
const ALLOWED = new Set(['https://app.example.com', 'https://admin.example.com']);

app.use((req, res, next) => {
  const origin = req.headers.origin;
  if (ALLOWED.has(origin)) {
    res.setHeader('Access-Control-Allow-Origin', origin);
    res.setHeader('Access-Control-Allow-Credentials', 'true');
    res.setHeader('Vary', 'Origin');
  }
  if (req.method === 'OPTIONS') {
    res.setHeader('Access-Control-Allow-Methods', 'GET,POST,PUT,DELETE');
    res.setHeader('Access-Control-Allow-Headers', 'Content-Type,Authorization');
    res.setHeader('Access-Control-Max-Age', '600');
    return res.sendStatus(204);
  }
  next();
});
```

“回显任意 `Origin` + `Allow-Credentials: true`”等价于对全网站开放凭证读取，是常见的高危配置，比 `*` 更危险，因为 `*` 至少不会带凭证。

## 排障顺序

![预检握手的三步流程](/images/cors-preflight-credentials-boundaries/preflight-flow.jpeg)

浏览器控制台的 CORS 报错通常不告诉你真正原因，按下面顺序验证：

1. 用 `curl -H 'Origin: https://app.example.com' -i` 直接看响应头，确认只有一份 `Access-Control-Allow-Origin`（重复头也会失败）。
2. 检查预检是否返回 2xx；3xx 重定向在预检中通常被拒绝。
3. 确认实际请求的头都在 `Access-Control-Allow-Headers` 里，大小写不敏感，但拼写必须一致。
4. 带凭证时检查是否为具体来源，以及是否有 `Allow-Credentials: true`。
5. 前端要读取自定义响应头（如 `X-Request-Id`）时，还要加 `Access-Control-Expose-Headers`。

## 上线检查清单

| 检查项 | 正确做法 |
| --- | --- |
| 来源 | 显式白名单，不用 `*` 配凭证 |
| 缓存 | 始终带上 `Vary: Origin` |
| 预检 | `OPTIONS` 免鉴权，返回 204/200 |
| 方法/头 | 按需最小集合，不要全量放开 |
| 凭证 | 仅必要接口开启 `Allow-Credentials` |
| 安全 | CORS 之外仍保留 CSRF 令牌与 `SameSite` |

CORS 的复杂度不在头本身，而在于它是浏览器与服务端共同执行的协议。把预检当成一条独立的路由、把凭证当成一种独立的模式来测试，绝大多数“跨域玄学”都会变成可复现的配置问题。
