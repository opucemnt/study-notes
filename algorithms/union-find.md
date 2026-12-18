# 算法：并查集，判断两个元素是否连通

```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))

    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]  # 路径压缩
            x = self.parent[x]
        return x

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra != rb:
            self.parent[ra] = rb

dsu = DSU(5)
dsu.union(0, 1)
dsu.union(1, 2)
print(dsu.find(0) == dsu.find(2))  # True，同一组
print(dsu.find(0) == dsu.find(3))  # False
```

- 每个集合用一棵树表示，根就是集合代表；find 找根，union 把两棵树合并。
- 路径压缩让树越查越扁，实际复杂度接近 O(1)。
- 典型场景：连通分量个数、朋友圈、最小生成树 Kruskal 里判环。
