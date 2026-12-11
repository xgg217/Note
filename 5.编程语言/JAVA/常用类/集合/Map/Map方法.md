# Map 方法

## 静态方法

+ Map.of(...) 创建不可变的 Map，最多支持 10 个键值对（of）

+ Map.ofEntries(...) 更多用 ofEntries

+ Map.copyOf(Map) 基于现有 Map 创建不可变副本
+ Map.entry(K, V) 创建不可变的 Map.Entry

## 增加 / 更新

+ `V put(K key, V value)` 添加或更新键值对。返回该键之前关联的值；若是新键则返回 `null`

+ `void putAll(Map<? extends K, ? extends V> m)` 将另一个 Map 的所有映射复制到当前 Map，键冲突时覆盖

+ `V putIfAbsent(K key, V value)` 仅当键不存在（或映射到 null）时才放入新值

## 删除

+ `V remove(Object key)`  删除键值对  返回被删除的值，键不存在返回 `null`

+ `boolean remove(Object key, Object value)` 仅当键当前映射到指定值时才删除（原子性条件删除）

+ `void clear()` 清空所有映射

## 查询 / 获取

+ `V get(Object key)` 获取键对应的值。键不存在返回 null；若值本身允许为 null，需配合 containsKey 区分

+ `int size()` 键值对数量

+ `boolean isEmpty()` 是否为空

+ `boolean containsKey(Object key)` 判断是否包含指定键。 比 `get() != null` 更可靠（尤其当值可为 null 时）

+ `boolean containsValue(Object value)` 判断是否包含指定值。通常需要遍历，性能不如 `containsKey`

