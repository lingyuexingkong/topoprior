# TopoPrior

结构化线性方程组的自动结构识别与路由求解。

面对 `Ax = b`，通用求解器通常不区分系数矩阵自带的结构，统一按一般稠密矩阵处理。TopoPrior 先判断矩阵属于哪一类结构，再把求解路由到对应的专用路径，省掉通用分解的冗余计算。基于 Python，CPU 即可运行，公开接口为后端托管算力调用。

## 当前公开范围

公开试用接口支持三类结构识别与求解：

- 循环矩阵（circulant）
- Toeplitz 矩阵
- 稀疏矩阵

完整版已完成 8 类结构的识别与路由，目前仅以托管服务形式提供，暂不对外分发源码；公开接口仅提供上述 3 类，其余结构暂不支持在线测试。本仓库收录接口说明与调用示例，不含核心实现、基准数据或复现脚本。

## 规模边界

公开接口对请求体大小与矩阵维度设上限；超出上限时网关返回 HTTP 413，并非常见求解失败。实测 2048 维循环矩阵的请求即返回 nginx 413，未给出应用层提示；精确上限维度与请求体大小尚未标定。超限场景请拆分为较小规模，或在 Issue 中说明需求。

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

## 评估口径

本仓库暂不包含基准数据与复现脚本，公开接口用于结构与精度评估。评估者可按以下口径自行建立对比：固定随机种子、明确矩阵规模与结构类型、以通用稠密求解（如 `numpy.linalg.solve` 的 LU 分解）为基线，检测耗时与求解耗时分开记录，相对残差按 `‖Ax−b‖ / ‖b‖` 用返回的 `x` 本地复算。

说明：接口返回的 `x` 目前保留约 6 位小数，因此用返回 `x` 本地复算的相对残差量级约为 10⁻⁶；接口 `residual` 字段与本地复算口径不一致，评估请以本地复算结果为准。不同规模与条件数下的耗时与精度会有差异，均以复跑输出为准。

## 交流

如果你在科研或工程里有具体的求解场景，或希望核对某类矩阵的精度与耗时，欢迎在 Issues 里写明矩阵规模、结构类型与对比基线，我们一起把账算一遍。完整版的评估与接入方式也可在 Issue 中说明需求后另行沟通。

## 示例代码授权

本仓库 README 中的 curl 与 Python 调用示例按 MIT 许可提供，可自由复制、修改与用于测试。

## 服务条款与边界

核心算法与实现不对外分发，仓库未附带开源许可证。公开接口仅供评估使用，不得将接口封装转售或作为对外计费服务。
