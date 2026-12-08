# @Documented

## 概述

+ 用于指定该元 Annotation 修饰的 Annotation 类将被 javadoc 工具提取成文档，即在生成文档时，可以看到该注释

  + 说明：定义为 `Documented` 的注解必须设置 `Retention` 值为 `RUNTIME`

  ```java
  @Documented
  @Retention(RetentionPolicy.RUNTIME)
  @Target(value={CONSTRUCTOR, FIELD, LOCAL_VARIABLE, METHOD, PACKAGE, MODULE, PARAMETER, TYPE})
  public @interface Deprecated {

      String since() default "";

      boolean forRemoval() default false;
  }
  ```

