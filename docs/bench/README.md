# 压测截图目录

本目录存放 `./bench` 与服务端指标截图，供根 README / `kvstore/README.md` 引用。

## 已有文件

| 文件名 | 内容 | 实测（WSL2） |
|--------|------|--------------|
| `mode0-pingpong.png` | `./bench ... 0 -P 1` 乒乓基线 | QPS ≈ 56,172 |
| `mode0-pipeline.png` | `./bench ... 0 -P 16` Pipeline | QPS ≈ 391,198 |

## 可选补充

| 文件名 | 内容 |
|--------|------|
| `mode3-sync.png` | `./bench ... 3`：SYNC 路径结果 |
| `thrdpool-metrics.png` | 服务端 stderr：`[thrdpool] queue=...` |

## 如何复现

```bash
# 终端 1
cd kvstore && ./kvstore 2000

# 终端 2
./bench 127.0.0.1 2000 8 100000 0 -P 1
./bench 127.0.0.1 2000 8 100000 0 -P 16
```

建议对 `-P` 在 **8～32** 做梯度压测，观察 QPS 与 P99 的权衡。
