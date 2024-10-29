# The Little Manual of API Design

> The Little Manual of API Design By Jasmin Blanchette

- [[PDF]  Jasmin Blanchette 2008 - The Little Manual of API Design](https://www.cs.vu.nl/~jbe248/api-design.pdf)

## 目录

> 是目录也是精华总结

1. Introduction  
    简介
2. Characteristics of Good APIs  
    好接口的特点
    - 2.1 Easy to learn and memorize  
        易于学习和记忆
    - 2.2 Leads to readable code  
        产生可读的代码
    - 2.3 Hard to misuse  
        难以误用
    - 2.4 Easy to extend  
        容易扩展
    - 2.5 Complete
        完备
3. The Design Process  
    (接口) 设计过程
    - 3.1 Know the requirements  
        了解需求
    - 3.2 Write use cases before you write any other code  
        写代码前，先写测试
    - 3.3 Look for similar APIs in the same library  
        查看类似库的接口设计
    - 3.4 Define the API before you implement it  
        先定义 API 然后实现
    - 3.5 Have your peers review your API  
        让其他人审阅你的设计
    - 3.6 Write several examples against the API  
        编写一些使用示例
    - 3.7 Prepare for extensions  
        预留可扩展性
    - 3.8 Don’t publish internal APIs without review  
        不要再未经审阅前发布内部接口
    - 3.9 When in doubt, leave it out  
        有疑问，先放下，不要带着疑问设计接口
4. Design Guidelines  
    (接口) 设计准则
    - 4.1 Choose self-explanatory names and signatures  
        使用自解释的名称与(类型)签名
    - 4.2 Choose unambiguous names for related things  
        为相关的事物使用无歧义的名称
    - 4.3 Beware of false consistency  
        谨防虚假的一致性
    - 4.4 Avoid abbreviations  
        避免使用缩写
    - 4.5 Prefer specific names to general names  
        使用特定的名称而不是一版名称
    - 4.6 Don’t be a slave of an underlying API’s naming practices  
        不要过于依赖于底层接口的命名
    - 4.7 Choose good defaults  
        选择良好的默认值
    - 4.8 Avoid making your APIs overly clever  
        避免让接口过于智能
    - 4.9 Pay attention to edge cases  
        关注边缘案例
    - 4.10 Be careful when defining virtual APIs  
        定义虚拟接口时要小心
    - 4.11 Strive for property-based APIs  
        尽可能设计成基于属性的接口
    - 4.12 The best API is no API  
        最好的接口就是没有接口

## Licenses

```c
// SPDX-License-Identifier: CC-BY-SA-4.0
```

This work is licensed under CC BY-SA 4.0.
To view a copy of this license, see [LICENSE](LICENSE),
or visit https://creativecommons.org/licenses/by-sa/4.0/
