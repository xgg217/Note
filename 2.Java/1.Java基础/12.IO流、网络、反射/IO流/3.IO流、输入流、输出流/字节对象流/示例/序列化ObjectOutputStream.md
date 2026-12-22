# 序列化 ObjectOutputStream

## 示例

+ 使用 ObjectInputStream 序列化 基本数据类型和一个 Dog 对象(name、age)，并保存到 data.dat 文件中

  ```java
  class Dog implements Serializable {
      private String name = "";
      private int age = 0;

      public Dog(String name, int age) {
          this.name = name;
          this.age = age;
      }
  }

  String dir = "D:\\LX\\JAVA\\demo7\\src\\com\\buffered_\\file\\data.dat";

  try (
          ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(dir));) {
      oos.writeInt(100); // int --> Integer(实现了 Serializable 接口)
      oos.writeBoolean(true); // boolean --> Boolean(实现了 Serializable 接口)
      oos.writeChar('a'); // char --> Character(实现了 Serializable 接口)
      oos.writeDouble(9.5); // double --> Double(实现了 Serializable 接口)
      oos.writeUTF("小哥哥"); // String(实现了 Serializable 接口)
      oos.writeObject(new Dog("小刚刚", 10));

      oos.close();
  } catch (Exception e) {
      // TODO: handle exception
      e.printStackTrace();
  }
  ```
