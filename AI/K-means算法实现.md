# 算法原理
无监督聚类算法,
首先随机指定n个中心(也就是分成n簇),计算每个元素到这些中心的距离,并按照距离分簇
然后根据簇里的所有元素的平均位置,当做新的中心
重复以上过程,直到中心稳定或每个簇内元素不再变化或达到循环上限

# 实现
这里使用Fashion-MNIST数据集,使用最简单的实现
```python
import numpy as np
from pathlib import Path

from torchvision import datasets
from sklearn.metrics import adjusted_rand_score

CLASS_NAMES = [
    "T-shirt/top", "Trouser", "Pullover", "Dress", "Coat",
    "Sandal", "Shirt", "Sneaker", "Bag", "Ankle boot",
]

# 加载 Fashion-MNIST
dataset = datasets.FashionMNIST(
    root=str(Path(__file__).parent / "data"),
    train=True,
    download=False,
)

# 用reshape将矩阵展开成向量,并且再转化到0-1,并将所有的图片拼接为一个矩阵
X = dataset.data.numpy().reshape(-1, 784).astype(np.float32) / 255.0
y = dataset.targets.numpy()#导入真实形状

k = 10#分组数量
rng = np.random.default_rng()#用种子生成随机数
X_sq = (X**2).sum(axis=1)#将矩阵的每个元素平方,并按行求和,也就是x的平方

# 1. 随机选 k 张图作为初始中心
centers = X[rng.choice(len(X), k, replace=False)].copy()

# 2. 迭代：分配样本 -> 更新中心
for _ in range(20):
    # 每个样本到 k 个中心的平方距离
    d2 = X_sq[:, None] - 2 * (X @ centers.T) + (centers**2).sum(axis=1)[None, :]
    labels = d2.argmin(axis=1)#按照行寻找最小值的索引

    # 每个簇的新中心 = 簇内所有样本的平均
    for c in range(k):
        members = X[labels == c]
        if len(members) > 0:#防止有簇没有样本
            centers[c] = members.mean(axis=0)#对簇内图片的每个像素求平均

# 用更新后的中心重新分配一次，得到最终结果
d2 = X_sq[:, None] - 2 * (X @ centers.T) + (centers**2).sum(axis=1)[None, :]
labels = d2.argmin(axis=1)

print("Inertia:", int(d2[np.arange(len(X)), labels].sum()))
print("ARI:", adjusted_rand_score(y, labels))

# 每个簇中数量最多的真实类别，作为这个簇的含义
for c in range(k):
    mask = labels == c
    counts = np.bincount(y[mask], minlength=10)
    top = int(counts.argmax())
    print(
        f"Cluster {c} -> {CLASS_NAMES[top]}  "
        f"(n={int(mask.sum())}, {counts[top] / mask.sum():.1%})"
    )
```

对于几个向量: 
- 图片向量:28\*28=784维
- 中心向量:28\*28维
- 全部样本矩阵X: 60000\*784个向量

距离公式(使用欧式距离):
![[Pasted image 20261207144438.png]]
也就是将每个维度的坐标求其差的平方和
因为根号不影响单调性,所以不影响分类,直接使用根号下的式子
将平方打开,可以改成:
![[Pasted image 20261207144638.png]]
也就是code里面的:
`d2 = X_sq[:, None] - 2 * (X @ centers.T) + (centers**2).sum(axis=1)[None, :]`


## 衡量指标
**Inertia（簇内平方和）和 ARI（调整兰德指数）**
- inertia:每个样本到自己所属簇的中心的距离平方之和。
    越小越好
- ARI:算法产生的聚类结果与数据真实类别之间的一致程度。
    越接近1越好,小于0说明聚类比随机聚类还要差
