# free-nodes

3 号项目（值机台）的免费节点渠道仓库：**公开源 → 解析 → 测活 → GeoIP → 按地区分桶订阅**。

- 产物：`subs/all.yaml`、`subs/all.txt`、`subs/<大区|子区|国家>.yaml|.txt`、`index.json`、`nodes.json`
- 更新：GitHub Actions 每天 2 次（01:00 / 09:00 UTC，即北京 09:00 / 17:00）
- 订阅地址永久不变（raw 直连），例如：
  - `https://raw.githubusercontent.com/<owner>/free-nodes/main/subs/all.yaml`
  - 国内镜像：页面自行拼 `https://ghfast.top/` 前缀

## 源

`scripts/build.py` 顶部 `SOURCES`，每个源记 `ok/count/error` 到 `index.json`；加源只改一个列表。

## 注意

- 解析用 YAML 库，不要用正则（name 行格式不统一，正则会把代理组名数进去）。
- GeoIP 用 ip-api 批量接口；**不信任节点名里的国旗**。
- 测活 v1 是 **TCP 连接测试**（`--probe`），延迟口径是 Actions 海外机器到节点的 TCP 握手耗时，只代表存活，不代表国内晚高峰速度。
