NESTED CLASS 
---

static nested class vs inner nested class  
1 helper classes makes their package more streamlined
2）增加了封装性  
3）让你的程序更加readable 更加maintainable（顶级类少了的话，更容易maintain）  
static inner class 能访问外层的static 
nested class 可以定义为static，但是顶层的不可以定义为static （只能是public ，private）  
static修饰类的时候不可以修饰不是static的  
  
static nested class 和 non-static nested class 的区别    
inner class = nested class  
1）inner class 需要outer class 的 reference  
static nested class 不需要  
2）inner class 可以访问 out of class 的 static 和 非 static， static nested class 都可以  
3）因为1点，inner class 必须create inner class 的 object， 必须要外层类的一个object    
static method 里面可以有this  ；this 只管自己  
* 在 inner class 里面不可以定义static method 
static 作用，通过类名直接访问  ； inner class不存在这个性质  
inner class 本身都需要outer class的一个reference  
inner class 可以引用 OuterClass.this (static 不可以，没有外层的reference）  


inner class 的 访问：  
先 create 一个外层class的object  再 create 内层的class（outer.new） 
static inner class 可以直接当一个类来使用   
  
只要能使用 static inner class 就使用 static inner class  
 

LOCAL CLASS  
---
  
定义在函数里面的类  （临时作用的类，用完了就甩了）（不是特别重要）  
1）定一个再static 里面的  
只能访问 final 和 effective final class（local class里面的变量声明周期可能超过其class 本身）
2）在 non-static 里面  
variable capture  
 
ANONYMOUS CLASS  
---  
可以 改写 method  

总结：  。。。。  

   
Muliti TOP CLASS：  
  
40:00  --- 待续

每次local 引用外面的变量 他会克隆一份，如果访问非final的，会出现问题 ，如果你把外面的改了，里面的到底改不改，会出现问题，所以不允许。  
为了让它capture的永远正确的  

和非静态里面的local class  
  
3） Anonymous class  
Iterator  
遍历一个collection  
  
泛型（Generics  
