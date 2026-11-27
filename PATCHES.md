# 本地补丁清单

本仓库是 cosmos/gogoproto 的 fork（origin = yokel00/gogopb），
供 antx 通过 git submodule + go.mod replace 引用。

- 上游：https://github.com/cosmos/gogoproto（remote: upstream）
- fork：https://github.com/yokel00/gogopb（remote: origin）
- 同步上游：`git fetch upstream && git merge upstream/main`

## 本地补丁

（暂无。每个本地改动一个 `patch: xxx` 提交，并在此登记目的，
合并上游冲突时按本清单裁决。）
