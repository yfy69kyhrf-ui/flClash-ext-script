# flClash-ext-script

FlClash / FIClash 扩展脚本，用于按地区自动生成代理组、批量注入分流规则、去重并校验策略组。

## 使用方式

在 FlClash 的扩展脚本 / 覆写中通过 URL 导入原始文件：

```
https://raw.githubusercontent.com/yfy69kyhrf-ui/flClash-ext-script/main/ext-script
```

## 配置说明

- `PROXY_GROUPS`：代理组定义（名称含 emoji、节点正则匹配、`includeDirect` 等）
- `RULE_GROUPS`：按策略组归类的新增规则，支持简写：
  - `google.com` / `*.google.com` → `DOMAIN-SUFFIX`
  - `=github.com` → `DOMAIN`（精确匹配）
  - `kw:jav` → `DOMAIN-KEYWORD`
  - `ip-cidr:1.2.3.0/24` → `IP-CIDR`（自动 no-resolve）
  - `geoip:cn` → `GEOIP`
  - 空格分隔可写多条；`条@组名` 可覆盖目标组；完整规则写法兼容
