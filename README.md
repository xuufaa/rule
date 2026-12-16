# OpenClash 精简分流规则（单 VPS 自用）

适用于单台海外 VPS 场景：**国内直连（DIRECT），海外及未命中流量走 `♻️ 自动选择`**。

## 文件说明

- `openclash_custom_rules.list`：OpenClash 自定义规则文件（纯 YAML 格式）。
  - 对应路由器路径：`/etc/openclash/custom/openclash_custom_rules.list`
  - 或在 LuCI 界面填入：**服务 → OpenClash → 覆写设置 → 规则设置 → 自定义规则**
- `proxy_cn_direct.ini`：在线订阅转换模板（INI 格式）。
  - 仅在使用 Subconverter 等在线订阅转换生成配置时，作为“自定义模板地址”填写 Raw 直链：
    `https://raw.githubusercontent.com/xuufaa/rule/main/proxy_cn_direct.ini`
