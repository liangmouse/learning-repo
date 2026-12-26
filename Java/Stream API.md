# Stream API · 找第一条符合要求的消息

课堂日期 2026-12-24（上海时间） · [课堂记录](alma://thread/mxzyznbzl8ve4iwpkaz/message/user-1798120871637) · [知识地图](../知识地图.md)

`filter` 留下条件为真的元素，`map` 做转换。两者都是惰性的中间操作。顺序流遇到 `findFirst()` 这样的短路终止操作时，找到第一项就可以停止。

```java
int result = Stream.of(1, 2, 3, 4, 5, 6)
    .filter(n -> n % 2 == 0)
    .map(n -> n * 10)
    .findFirst().orElse(-1);
```

1 被过滤，2 通过后映射成 20，随即停止。这里 filter 执行两次，map 一次。若条件换成 `n > 6`，filter 六次，map 零次，`findFirst()` 返回空 Optional，`orElse` 给出 -1。

对照 JS 数组的 `filter().map()`，Java 顺序流可以按元素逐个走完这条流水线。

## 课堂表现

曾准确算出全被过滤时的 6 次和 0 次，对最终值猜过 undefined。后续给出过 -1，换题确认空值处理即可。

**换个场景**　把条件改成 `n > 4`，两步各执行几次，最终返回多少？
