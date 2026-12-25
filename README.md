# TopoPrior

结构化线性方程组的自动结构识别与路由求解。

面对 `Ax = b`，通用求解器通常不区分系数矩阵自带的结构，统一按一般稠密矩阵处理。TopoPrior 先判断矩阵属于哪一类结构，再把求解路由到对应的专用路径，在保持数值精度的前提下省掉通用分解的冗余计算。基于 Python，CPU 即可运行，公开接口为后端托管算力调用。

## 当前公开范围

公开试用接口支持三类结构识别与求解：

- 循环矩阵（circulant）
- Toeplitz 矩阵
- 稀疏矩阵

完整版已完成 8 类结构的识别与路由，目前仅以托管服务形式提供，暂不对外分发源码。本仓库收录接口说明、调用示例与基准复现方式，不含核心实现。

## 快速试用

```bash
curl -X POST https://lingyuexingkong.com/api/topoprior/solve \
  -H "Content-Type: application/json" \
  -d '{"A":[[1,2],[3,4]],"b":[1,1]}'
```

返回字段：`x`、`structure`、`solve_time_ms`、`residual`、`transform_type`。

128 维循环矩阵示例（可用于确认结构识别是否命中）：

```python
import numpy as np
import requests

n = 128
rng = np.random.default_rng(0)
row0 = rng.standard_normal(n)
A = np.array([np.roll(row0, i) for i in range(n)])
b = rng.standard_normal(n)

res = requests.post(
    "https://lingyuexingkong.com/api/topoprior/solve",
    json={"A": A.tolist(), "b": b.tolist()},
    timeout=30,
).json()
print(res["structure"], res["solve_time_ms"], res["residual"])
```

该输入下 `structure` 返回 `circulant`。接口带有限流保护，面向学术与工程评估，请勿高频并发请求。

## 基准与口径

仓库的 `benchmarks/` 目录给出公开的复现方式：固定随机种子、矩阵规模、结构类型、对比基线（通用稠密求解）以及计时与残差的统计口径。检测耗时与求解耗时分开记录，相对残差按 `‖Ax−b‖ / ‖b‖` 计算，不以接口 `residual` 字段代替本地复算。

数值结果以复跑输出为准；不同规模与条件数下的加速比会有差异。

## 交流

如果你在科研或工程里有具体的求解场景，或希望核对某类矩阵的精度与耗时，欢迎在 Issues 里写明矩阵规模、结构类型与对比基线，我们一起把账算一遍。完整版的评估与接入方式也可在 Issue 中说明需求后另行沟通。

## 许可与边界

本仓库仅包含接口文档与调用示例，核心算法与实现不对外分发。仓库未附带开源许可证，示例与接口按原样提供，仅供评估使用；不得将接口封装转售或作为对外计费服务。
