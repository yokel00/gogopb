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
2. `patch: fix printAtom for int32/uint32/int64/uint64`（generator.go）
   - `g.P` 支持 int 系数值打印（上游只处理 int）。
3. `patch: generate New/NewMsg constructors`（generator.go）
   - 注入 `New() proto.Message`（接口返回，供消息契约接口）与
     `NewMsg() *T`（强类型直用）；配合 antx skeleton 消除每条消息
     一次的 reflect.New（bench：18.9ns/48B → 0.27ns/0B）。
4. `patch: add install-v2 make target with -v2 suffix`（Makefile）
   - `make install-v2` 将全部 protoc-gen-* 插件以 `-v2` 后缀安装到
     GOPATH/bin（如 protoc-gen-gogofast-v2），不覆盖本地已有的官方
     命名二进制；protoc 调用：`--gogofast-v2_out=...`。
