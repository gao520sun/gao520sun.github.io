# restricted-domains.json

Collecto 的远程域名限制配置。改动只改这个文件，App 不需要发版。

- 生产地址：`https://gao520sun.github.io/collecto/config/restricted-domains.json`
- 缓存策略：CDN 有约 10 分钟缓存，改完约 10 分钟内全球生效。

## 字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `schemaVersion` | number | 结构版本。只有字段结构不兼容变化时才 +1。 |
| `version` | number | 内容版本。每次增删规则必须 +1，App 用它判断是否比本地缓存的更新。 |
| `updatedAt` | string | ISO 8601 UTC 时间，仅用于排查。 |
| `defaultAction` | string | 固定 `"allow"`。表示未命中规则时一律放行。 |
| `ttlHours` | number | 建议的刷新间隔（小时）。App 可据此决定多久重新拉一次。 |
| `contactEmail` | string | 命中限制时展示给用户的申诉邮箱。 |
| `rules` | array | 规则列表，可为空数组。为空即全部允许。 |

### rules 条目

| 字段 | 类型 | 说明 |
|---|---|---|
| `host` | string | 裸域名，全小写，不带协议、路径、`www.`。 |
| `includeSubdomains` | boolean | `true` 时命中所有子域（`m.`、`www.` 等）。 |
| `scope` | string[] | `detect`（不嗅探）、`download`（不下载）、`open`（不在内置浏览器打开）。默认只填前两个。 |

示例：

```json
{ "host": "example-video.com", "includeSubdomains": true, "scope": ["detect", "download"] }
```

## App 侧必须满足的语义

1. **失败放行**：网络失败、超时、HTTP 非 200、JSON 解析失败、字段缺失 → 一律允许，并使用上一次成功的缓存；没有任何缓存时使用 App 内置种子名单。
2. **后缀匹配而非包含匹配**：命中判断以点号边界为准。`youtube.com` 命中 `m.youtube.com`，但不得命中 `notyoutube.com`。比较前统一小写、去尾部点、做 IDN → punycode 转换。
3. **校验最终地址**：除页面主机名外，还要校验跳转后的最终 URL 主机名与媒体直链的主机名，避免规则被跨域 CDN 绕过。
4. **只拦能力，不拦浏览**（除非规则显式包含 `open`）：命中 `detect`/`download` 时，用户仍可正常浏览该网站。
5. **命中时给出明确提示**，包含 `contactEmail`，不要静默失败。
6. **版本单调**：只有远程 `version` 大于本地缓存版本时才覆盖缓存；本地缓存需持久化。
7. **内置种子名单**：App 内需硬编码一份最小名单，用于首次启动、离线与远程不可用的场景，内容与远程规则保持独立。

## 运营约定

- 公开文件里只写域名与范围，**不写限制原因**。原因、来函方、处理时间记在内部台账，保留两年。
- 收到权利投诉并核实成立后：新增规则 → `version` +1 → 更新 `updatedAt` → 提交。
- 解除限制同样走版本号递增，不要直接改回旧内容。

## 校验

提交前用下面任一方式确认是合法 JSON：

```bash
python3 -m json.tool restricted-domains.json > /dev/null && echo OK
```
