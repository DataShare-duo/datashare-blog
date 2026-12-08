---
title: Hive中的LEFT SEMI JOIN 与 MAPJOIN 作用
slug: Hive/20261208-Hive中的LEFT-SEMI-JOIN-与-MAPJOIN-作用
published: 2026-12-08
description:  LEFT SEMI JOIN 和 MAPJOIN 的作用
image: /hive.png
showCoverInPost: false
tags: [Hive, SQL, JOIN, 执行计划]
category: Hive/SQL优化
draft: false
---

# 背景

假设有一张订单明细大表，现在只想取出指定用户的订单，不需要用户表中的其他字段

这类需求可以写 `LEFT SEMI JOIN`，也可以写普通 `JOIN`，再加上 `MAPJOIN` 提示

它们有什么区别，应该怎么选？

先记住一句话

**LEFT SEMI JOIN 决定保留哪些记录，MAPJOIN 影响关联怎样执行，两者可以一起使用**

# 一、LEFT SEMI JOIN 是什么

`LEFT SEMI JOIN` 是左半连接，作用是用右表筛选左表，只返回存在匹配的左表记录

放到订单场景中，就是

**用户在指定名单里，就保留这个用户的订单**

订单表 `demo_orders` 中有下面几条虚构数据

| order_id | user_id | amount |
| -------- | ------- | -----: |
| O001     | U001    |    100 |
| O002     | U002    |    200 |
| O003     | U003    |    300 |

指定用户名单 `demo_target_users` 包含 U001 和 U003，筛选后只保留 O001 和 O003

半连接有两个重要特点

- **只返回左表字段**，本例只能返回订单表字段，不返回用户名单中的字段
- **右表重复不会增加结果行数**，即使用户名单中 U001 出现两次，那么订单表 O001 也只返回一次

普通 `JOIN` 则不同，如果用户名单中 U001 出现两次，关联之后，订单表 O001 会返回两次

注意，半连接不是给订单去重，订单表本身如果有重复记录，仍然会保留

# 二、MAPJOIN 是什么

Map Join 是一种执行关联的方式，在 MapReduce 场景中，把小表构建成内存哈希表，大表数据在 Map 端完成匹配，避免为了这次关联把大表送到 Reduce 端

SQL 中常用下面的提示表达这个意图

```text
SELECT /*+ MAPJOIN(u) */ ...
```

`u` 是小表别名，提示写在 `SELECT` 后面

需要区分两件事

- **写了 MAPJOIN 提示**，不代表 Hive 一定采用了提示
- **没写 MAPJOIN 提示**，也不代表不会走 Map Join，Hive 可以自动选择

Map Join 不会改变原来的关联语义

# 三、两者有什么区别

可以从两个问题理解

**LEFT SEMI JOIN 回答：这条订单要不要保留**

只要右表存在匹配用户，就保留订单，不关心右表有几条匹配记录

**MAPJOIN 回答：这个关联能不能用小表内存匹配的方式执行**

它不负责决定重复记录怎么处理，也不负责决定能否返回右表字段

所以，`LEFT SEMI JOIN + MAPJOIN` 并不矛盾，它表示

**用半连接筛选订单，同时提示 Hive 考虑内存关联**

# 四、用完整 SQL ，分三种进行对比

下面统一使用两张示例表

- `demo_orders`：订单大表，字段为 `order_id`、`user_id`、`amount`，分区字段为 `dt`
- `demo_target_users`：指定用户名单，只需要 `user_id` 字段

示例查询 `20261201` 分区，实际使用时替换成自己的表名和日期

为了让三种写法结果一致，都先按 `user_id` 去重名单，**半连接本身不要求右表去重，这一步主要是保证普通 JOIN 对照不放大结果**

## 1. LEFT SEMI JOIN

```sql
EXPLAIN
WITH u AS (
    SELECT user_id
    FROM demo_target_users
    WHERE user_id IS NOT NULL
    GROUP BY user_id
)
SELECT
    o.order_id,
    o.user_id,
    o.amount
FROM demo_orders o
LEFT SEMI JOIN u
    ON o.user_id = u.user_id
WHERE o.`dt` = '20261201'
;
```

含义是：只保留用户名单内的订单，不提示执行方式

## 2. JOIN + MAPJOIN

```sql
EXPLAIN
WITH u AS (
    SELECT user_id
    FROM demo_target_users
    WHERE user_id IS NOT NULL
    GROUP BY user_id
)
SELECT /*+ MAPJOIN(u) */
    o.order_id,
    o.user_id,
    o.amount
FROM demo_orders o
JOIN u
    ON o.user_id = u.user_id
WHERE o.`dt` = '20261201'
;
```

这是普通内连接，加上小表内存关联提示，因为右表已去重，本例不会重复输出订单

## 3. LEFT SEMI JOIN + MAPJOIN

```sql
EXPLAIN
WITH u AS (
    SELECT user_id
    FROM demo_target_users
    WHERE user_id IS NOT NULL
    GROUP BY user_id
)
SELECT /*+ MAPJOIN(u) */
    o.order_id,
    o.user_id,
    o.amount
FROM demo_orders o
LEFT SEMI JOIN u
    ON o.user_id = u.user_id
WHERE o.`dt` = '20261201'
;
```

含义是：保留半连接语义，再加小表内存关联提示

三个代码块都使用普通 `EXPLAIN`，只查看计划，不执行目标查询的数据处理任务；需要查询结果时去掉开头的 `EXPLAIN`，复用前先确认表结构和分区

# 五、三种执行计划对比

> 基于 Hive 3.1.3、MapReduce 环境，仅展示关联结构；订单数据为虚构示例，未在集群执行这组订单示例

在本次测试中，小表关联键已去重，查询只返回大表字段，观察到三种写法的执行计划主体一致

| SQL 写法                 | 执行计划中的关联方式     | 说明                           |
| ------------------------ | ------------------------ | ------------------------------ |
| LEFT SEMI JOIN           | MapJoin + Left Semi Join | 没写提示，也自动选择了 MapJoin |
| JOIN + MAPJOIN           | MapJoin + Left Semi Join | 本次普通内连接被优化成半连接   |
| LEFT SEMI JOIN + MAPJOIN | MapJoin + Left Semi Join | 与不加提示的半连接采用相同策略 |

可以把关键结构简化成

```text
小表分支
TableScan
  -> Group By Operator
  -> HashTable Sink Operator

大表分支
TableScan
  -> Map Join Operator
       condition map:
         Left Semi Join 0 to 1
```

看计划时，重点关注两个位置

- `HashTable Sink Operator`：小表侧准备哈希表
- `Map Join Operator` 下的 `Left Semi Join` 方式执行半连接

**这次无提示的半连接已经走了 MapJoin，所以没有证据表明再加提示就会更快**

另外，普通 JOIN 被改成半连接，只是这次“右表去重、只取左表字段”条件下的结果，不能推断所有 JOIN 都会这样优化，还需要依赖于集群的环境配置

# 六、总结

只用用户名单筛选订单、不需要右表字段时，建议按这个顺序处理

1. **默认写 LEFT SEMI JOIN**，先把“存在即可”的筛选意思写准确
2. **查看 EXPLAIN**，如果已经选择 MapJoin，就不必为了提示改成普通 JOIN
3. **没有选择 MapJoin 时**，再检查小表规模、统计信息和配置，不要只看行数就强行加提示

小表需要能放入内存，MapJoin 也不会替代大表分区过滤

如果要返回用户标签等右表字段，或者业务需要每个匹配组合都输出一行，那么就得使用相应的普通连接

**先选对连接语义，再看执行方式，不把 MAPJOIN 当成更快的 JOIN 语法**


# 历史相关文章
- [Hive中对相邻访问时间进行归并分组](../../Hive/Hive中对相邻访问时间进行归并分组/)
- [Hive中各种日期格式转换方法总结](../../Hive/Hive中各种日期格式转换方法总结/)



**************************************************************************
**以上是自己实践中遇到的一些问题，分享出来供大家参考学习，欢迎关注微信公众号：DataShare ，不定期分享干货**








