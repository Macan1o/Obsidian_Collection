---
created: 2026-08-12T10:17
---


---

> this 的核心本质是：<mark style="background:#d3f8b6">指向当前正在执行这段代码的对象</mark>

### 在常规派语言中「Java / C++ / C# / TypeScript（类与对象）」

`this` 的指向是**死板的、固定的**，谁实例化了这个类，this 就是谁

#### 场景一：区分「成员变量」和「局部变量」

```java
public class Phone {
    String name; // 这是手机自己的属性（成员变量）

    // 构造函数：造手机时传入一个名字
    public Phone(String name) { // 这里的 name 是外面传进来的参数（局部变量）
        // name = name; // ❌ 错误！程序分不清谁是谁，等于自己给自己赋值
        this.name = name; // ✅ 正确！左边“我的name” = 右边“传进来的name”
    }
}

```

在该类中，构造了一个属性 `name` 属于成员属性，构造一个函数，接收一个局部变量参数 `name` ，因此赋值没有问题

#### 场景二：当前类的方法里，调用自己的其他方法

```java
public class Dog {
    public void bark() {
        System.out.println("汪汪！");
    }

    public void meetStranger() {
        this.bark(); // 调用“我自己”的 bark 方法（这里的 this 通常可以省略不写）
    }
}
```

在当前类中直接调用类中的方法，this 指代这个类

#### 场景三：把自己作为参数传给别人

### JavaScript 特殊 this

独立调用，前面没有点（.）的话 默认指向全局对象（浏览器里是 `window`；严格模式下是 `undefined`）

显示绑定和隐式绑定以及new的绑定

