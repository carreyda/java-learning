# MySQL 只读查询清单（analyze-db 专用）

**使用前提**：已完成 SKILL.md 中的「安全检查」（开发/测试库、只读账号）。以下语句全部只读。`<schema>` 为库名，`<table>` 为表名，均需替换。

> 禁止使用：`EXPLAIN ANALYZE`（会真实执行）、`SELECT ... FOR UPDATE`、任何 DML/DDL、`INTO OUTFILE`。

---

## 1. 权限与环境确认

```sql
SELECT CURRENT_USER(), DATABASE(), VERSION();
SHOW GRANTS FOR CURRENT_USER();
```

出现 `INSERT/UPDATE/DELETE/DROP/ALTER/ALL PRIVILEGES` 时停止，要求更换只读账号。

---

## 2. 表清单与规模

```sql
SELECT TABLE_NAME, TABLE_COMMENT, ENGINE, TABLE_ROWS,
       ROUND(DATA_LENGTH/1024/1024, 1)  AS data_mb,
       ROUND(INDEX_LENGTH/1024/1024, 1) AS index_mb,
       CREATE_TIME, UPDATE_TIME
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = '<schema>' AND TABLE_TYPE = 'BASE TABLE'
ORDER BY TABLE_NAME;
```

说明：`TABLE_ROWS` 对 InnoDB 是**估计值**，用它判断量级，不要当精确行数；大表不要 `COUNT(*)`。

---

## 3. 字段信息

单表：

```sql
SELECT ORDINAL_POSITION, COLUMN_NAME, COLUMN_TYPE, IS_NULLABLE,
       COLUMN_DEFAULT, COLUMN_KEY, EXTRA, COLUMN_COMMENT
FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = '<schema>' AND TABLE_NAME = '<table>'
ORDER BY ORDINAL_POSITION;
```

完整建表语句：

```sql
SHOW CREATE TABLE `<table>`;
```

找出没有注释的字段：

```sql
SELECT TABLE_NAME, COLUMN_NAME, COLUMN_TYPE
FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = '<schema>' AND (COLUMN_COMMENT IS NULL OR COLUMN_COMMENT = '')
ORDER BY TABLE_NAME, ORDINAL_POSITION;
```

找出用浮点存储的可能的金额字段：

```sql
SELECT TABLE_NAME, COLUMN_NAME, COLUMN_TYPE
FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = '<schema>' AND DATA_TYPE IN ('float', 'double');
```

---

## 4. 索引信息

单表：

```sql
SHOW INDEX FROM `<table>`;
```

全库汇总（按索引聚合列顺序）：

```sql
SELECT TABLE_NAME, INDEX_NAME, NON_UNIQUE,
       GROUP_CONCAT(COLUMN_NAME ORDER BY SEQ_IN_INDEX) AS columns_in_index,
       MAX(CARDINALITY) AS cardinality
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = '<schema>'
GROUP BY TABLE_NAME, INDEX_NAME, NON_UNIQUE
ORDER BY TABLE_NAME, INDEX_NAME;
```

没有主键的表：

```sql
SELECT t.TABLE_NAME
FROM information_schema.TABLES t
LEFT JOIN information_schema.TABLE_CONSTRAINTS c
  ON c.TABLE_SCHEMA = t.TABLE_SCHEMA AND c.TABLE_NAME = t.TABLE_NAME
 AND c.CONSTRAINT_TYPE = 'PRIMARY KEY'
WHERE t.TABLE_SCHEMA = '<schema>' AND t.TABLE_TYPE = 'BASE TABLE' AND c.CONSTRAINT_NAME IS NULL;
```

---

## 5. 外键（物理）

```sql
SELECT TABLE_NAME, COLUMN_NAME, REFERENCED_TABLE_NAME, REFERENCED_COLUMN_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = '<schema>' AND REFERENCED_TABLE_NAME IS NOT NULL;
```

微服务项目结果为空很常见，说明关联靠业务 ID，需从代码推断逻辑关联。

---

## 6. 状态/枚举字段取值分布

**只对非敏感列执行**，并带 `LIMIT`：

```sql
SELECT `status`, COUNT(*) AS cnt
FROM `<table>`
GROUP BY `status`
ORDER BY cnt DESC
LIMIT 50;
```

要点：

- 大表（估计超过约 100 万行）先确认该列有索引，或改用 `WHERE create_time >= <近期时间>` 限定范围，避免全表扫描。
- 只记录"取值 + 占比量级"，不要记录具体业务记录。

---

## 7. 执行计划（只用 EXPLAIN）

```sql
EXPLAIN SELECT ... FROM `<table>` WHERE ... ;   -- 把 Mapper 里的查询改成具体参数
```

重点看：

| 字段    | 关注                                                          |
| ------- | ------------------------------------------------------------- |
| `type`  | `ALL` 全表扫描；`index` 全索引扫描；`ref/range/const` 较好    |
| `key`   | 实际使用的索引，`NULL` 表示没用索引                           |
| `rows`  | 预估扫描行数                                                  |
| `Extra` | `Using filesort`、`Using temporary`、`Using where` 的组合含义 |

注意：参数要用**合理的示例值**，且 `SELECT` 本身必须带条件或 `LIMIT`；`EXPLAIN` 不执行语句，但仍要避免构造异常昂贵的语句。

---

## 8. 逻辑删除/租户等通用字段探测

```sql
SELECT TABLE_NAME, COLUMN_NAME, COLUMN_TYPE, COLUMN_COMMENT
FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = '<schema>'
  AND COLUMN_NAME IN ('deleted', 'is_deleted', 'del_flag', 'version', 'tenant_id',
                      'create_time', 'update_time', 'creator', 'updater');
```

用来快速判断全库的通用字段约定。

---

## 敏感列速查（不得 SELECT 其取值）

字段名含以下关键词时，**只看结构，不查数据**：
`phone` `mobile` `tel` `email` `id_card` `idcard` `identity` `password` `pwd` `salt` `token` `secret` `key` `address` `real_name` `bank` `card_no` `openid` `ip`
