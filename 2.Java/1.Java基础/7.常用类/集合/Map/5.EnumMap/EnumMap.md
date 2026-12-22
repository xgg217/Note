# EnumMap

## 概述

+ EnumMap 是 Java 中专为枚举类型键设计的高性能 Map 实现
+ 它与 EnumSet 的设计哲学一致：利用枚举的有限性和固定顺序，用数组替代哈希表，从而获得极致的紧凑性和速度


const row = {
  1: {
    key: "1",
    value: "xx",
  },
  2: {
    key: "2",
    value: "xx",
  }
} as const;