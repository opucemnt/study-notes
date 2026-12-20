# 网络：traceroute 看包经过了哪些节点

```bash
traceroute example.com
traceroute -n example.com   # 不反解域名，快
mtr example.com             # 持续测，每跳的丢包率都看得到（需要安装）
```

- 输出每行是一跳：`* * *` 表示那一跳没回包（可能是禁 ICMP）。
- 卡在某一跳不动：问题大概率在那一跳的下一段链路。
- `mtr` 比 `traceroute` 好用，能看到每跳的实时丢包，定位网络抖动神器。
