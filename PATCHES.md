# 本地补丁清单

本仓库是 cosmos/gogoproto 的 fork（origin = yokel00/gogopb），
供 antx 通过 git submodule + go.mod replace 引用。

- 上游：https://github.com/cosmos/gogoproto（remote: upstream）
- fork：https://github.com/yokel00/gogopb（remote: origin）
- 同步上游：`git fetch upstream && git merge upstream/main`

## 本地补丁

1. `patch: generate MsgName/MsgId32/MsgId64 methods`（protoc-gen-gogo/generator/generator.go）
   - generateCommonMethods 注入 `MsgName() string`（proto 全名，与 protov2
     `Descriptor().FullName()` 同基准：proto 命名，嵌套消息沿 parent 链上溯）、
     `MsgId32() uint32`（murmur3 编译期定死）、`MsgId64() uint64`（xxhash，
     32 位冲突时的兜底）；
   - 用途：antx skeleton 的消息路由 ID 零反射零哈希；编解码走 gogo 生成的
     Marshal/Unmarshal 直生成代码；
   - 新增依赖：twmb/murmur3、cespare/xxhash/v2。
