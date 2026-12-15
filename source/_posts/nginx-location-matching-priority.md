---
title: Nginx location 匹配别靠试：优先级、正则与 proxy_pass 路径改写
date: 2026-12-16 03:06:38
tags:
  - Nginx
  - 反向代理
  - Web 架构
categories:
  - 后端工程
---

![请求经过反向代理并按路径分流](/images/nginx-location-matching-priority/cover.jpeg)

改一行 `location` 就上线试错，是 Nginx 配置里最常见的浪费：静态资源莫名被后端接管、`/api` 接口返回 404、`proxy_pass` 后面多写一个斜杠导致路径重复。这些现象大多不是玄学，而是同一套匹配规则在不同位置生效。把优先级想清楚，配置就能一次写对。

<!-- more -->

## 匹配顺序：先精确，再最长前缀，最后正则

Nginx 对每个请求只选择一个 `location`，顺序固定：

1. 先找 `=` 精确匹配，命中就直接结束。
2. 再找普通前缀和 `^~` 前缀中最长的一个，先记住它。
3. 如果这个最长前缀带 `^~`，直接使用它，不再看正则。
4. 否则按配置文件中的出现顺序依次测试正则，第一个命中即采用。
5. 正则全部落空时，回到第 2 步记住的最长前缀。

![从精确匹配到最长前缀的优先级层次](/images/nginx-location-matching-priority/priority.jpeg)

| 修饰符 | 语义 | 命中后是否继续 |
| --- | --- | --- |
| `=` | URI 完全相等 | 立即结束 |
| `^~` | 前缀匹配，且禁止正则 | 作为最长前缀时结束 |
| 无修饰符 | 普通前缀匹配 | 记住最长者，继续看正则 |
| `~` / `~*` | 正则，区分 / 不区分大小写 | 按书写顺序取第一个 |
| `@name` | 命名位置 | 只能被内部跳转调用 |

注意第 4 步的顺序来自配置文件，而不是路径长度。下面两条正则，`/download/` 永远先被测试：

```nginx
location ~ ^/download/.*\.zip$ { ... }
location ~ ^/download/private/ { ... }
```

## 前缀不是路径段边界

`location /api` 匹配的是字符串前缀，`/apifoo`、`/api-v2` 也会命中。想只匹配路径段，就要带上斜杠：`location /api/`。反过来，`location /api/` 不会匹配 `/api` 本身，需要额外补一条 `location = /api`。

`^~` 常被误解为“优先级更高”。它真正的作用是：当它同时是最长前缀时，跳过正则检查。若另一个普通前缀更长，`^~` 依然会输。

## proxy_pass 带不带 URI，结果完全不同

这是路径重复的根源。`proxy_pass` 后面只有主机时，原始 URI 原样转发；带了 URI（哪怕只有一个 `/`），就会用该 URI 替换掉命中的 location 前缀。

```nginx
location /api/ {
    proxy_pass http://backend/;   # /api/users -> /users
}

location /api/ {
    proxy_pass http://backend;    # /api/users -> /api/users
}
```

![带 URI 时替换 location 前缀，不带 URI 时原样透传](/images/nginx-location-matching-priority/rewrite.jpeg)

另外，正则 location 和命名 location 里的 `proxy_pass` 不允许带 URI，写了会直接启动失败，需要改用 `rewrite` 或捕获组拼接。

## rewrite 的 last 与 break

`rewrite` 改写路径后，流程是否重新匹配 location，取决于标志位：

| 标志 | 行为 |
| --- | --- |
| `last` | 用新 URI 重新执行 location 匹配 |
| `break` | 停止改写，留在当前 location 内继续处理 |
| 无 | 继续执行当前 location 里后续的 rewrite 指令 |

很多“规则明明写了却不生效”的问题，都是 `last` 把请求交给了另一条 location，而那条 location 又恰好优先于你以为会命中的正则。调试时先确认改写后的 URI，再确认它落到了哪一条规则上。

## alias、root 与内部跳转

`root` 会把完整 URI 拼到根目录后，`alias` 则用别名替换 location 前缀：

```nginx
location /static/ {
    alias /data/www/static/;   # /static/a.png -> /data/www/static/a.png
}
```

`try_files` 的最后一个参数若不是文件而是 URI，会触发内部跳转并重新走一遍 location 匹配。规则写错时，`/index.html` 又被同一条规则接住，就会出现 `rewrite or internal redirection cycle`。内部跳转默认上限是 10 次，超限即返回 500。

## 用证据代替猜测

```bash
nginx -T                        # 查看合并后的完整配置
nginx -s reload                 # 先 -t 校验再重载
curl -sI http://127.0.0.1/api/users
```

排障时把 `error_log` 调到 `debug`，日志会打印 `using configuration` 与 `test location`，明确告诉你最终选中了哪一条。再配合 `curl -v` 观察实际请求路径，比反复改配置快得多。

最后几条经验：静态资源统一走 `^~` 前缀，避免被正则抢走；正则按从具体到宽泛排列；`proxy_pass` 的斜杠与 `location` 结尾保持一致；任何路径改写都用一条真实请求验证，而不是只看配置像不像。
