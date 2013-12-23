```sql
-- [addPerson]
insert into person(id, sex, name)
values(##, ##, ##)
```

```java
new Mql().id("addPerson").params("a001", "0", "order").execute(); // 数据进入dba库
new Mql().id("addPerson").params("b001", "1", "bingoo").execute(); // 数据进入dbb库
new Mql().id("addPerson").params("c001", "0", "huang").execute(); // 数据进入dbc库
```