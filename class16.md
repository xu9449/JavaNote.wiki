static  
inner class 可以访问静态和非静态  
也可以访问outer class的out.this  
嵌套类  
定义在一个static method里面的local class  
localcalss 里面不能定义static变量  
里面可以引用没有动过的实际变量（effecgively final 或者final）  
variable capture  
每次local 引用外面的变量 他会克隆一份，如果访问非final的，会出现问题 ，如果你把外面的改了，里面的到底改不改，会出现问题，所以不允许。  
为了让它capture的永远正确的  

和非静态里面的local class  
  
3） Anonymous class  
Iterator  
遍历一个collection  
  
泛型（Generics  
