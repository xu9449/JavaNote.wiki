1） 泛型  
---
泛型参数  泛型变量  
泛型可以帮助你做类型检查  
generic method  
内部就可以大范围地使用 generic classes  
example2: 比较2元类  
调用泛型的时候，完全不用写参数列表  
  
泛型方法   
语法    
1）多了一个类型参数列表  
刚好放在返回类型前面    
2）泛型参数列表的数量  
可以有多个  
极少用到3个类型变量  
命名  
4.重要  使用的所有的泛型的时候 它所代表的类型必须是对象 不可以用primitive type  
  
Advanced Feature  
比大小  
引进来的元素需要有能比较的特性  
如何在泛型中表达出来呢（extends comparable<E>）  
upper bound  ： 向下的关系  
  
### 泛型类
区别 声明的地方在哪里  
放在类名的后面  
用泛型类本身的参数 不需要声明  
  
创建对象  
用上面的  
  
Java泛型实现原理  
尽可能简单直接  提出feature和实现  
raw type  
  
  
### 通配符的使用 wildcard    
没有继承关系 如果鸡蛋盒和鸡盒  
本质上都是list  
？super（lower bounded wildcard）  




2）文件输入输出  
--- 