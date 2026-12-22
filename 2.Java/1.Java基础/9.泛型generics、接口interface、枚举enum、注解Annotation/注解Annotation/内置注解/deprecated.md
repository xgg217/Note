# @deprecated

## 概述

+ 用于表示某个程序元素（类、方法等）已过时

  + 即不再推荐使用，但是任然可以使用

+ 可以修饰方法、类、字段、包、参数等

  ```java
  @Deprecated
  class Father {

      @Deprecated
      public void fly() {
          System.out.println("方法");
      }
  }
  ```

+ 作用：可用于新旧版本的兼容和过渡

## 源码

+ 源码

  ```java
  @Documented
  @Retention(RetentionPolicy.RUNTIME)
  @Target(value={CONSTRUCTOR, FIELD, LOCAL_VARIABLE, METHOD, PACKAGE, MODULE, PARAMETER, TYPE})
  public @interface Deprecated {
      /**
      * Returns the version in which the annotated element became deprecated.
      * The version string is in the same format and namespace as the value of
      * the {@code @since} javadoc tag. The default value is the empty
      * string.
      *
      * @return the version string
      * @since 9
      */
      String since() default "";

      /**
      * Indicates whether the annotated element is subject to removal in a
      * future version. The default value is {@code false}.
      *
      * @return whether the element is subject to removal
      * @since 9
      */
      boolean forRemoval() default false;
  }
  ```
