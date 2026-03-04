# Project Overview

本项目实现经典 Chaos Game 算法，
生成分形吸引子 —— Sierpiński Triangle。

该系统属于 Iterated Function System (IFS) 的实现。

通过随机选择顶点并执行线性收缩映射，
系统在二维平面上生成自相似分形结构。

---

## 算法核心流程

1. 初始化顶点集合
2. 选择随机初始点
3. 随机选择顶点
4. 按比例 r 收缩
5. 重复迭代

当 r = 1/2 时，
系统收敛至经典谢尔宾斯基三角形。