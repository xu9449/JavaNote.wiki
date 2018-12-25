## 基础课01  
看教案补齐内容  
  
## 基础课02   
### 控制语句
问： 什么时候 for 循环和 while 循环不等价？ 
出现 continue 不等价， continue 跳过当前循环节， for 的条件加一在程序首，while 会直接跳过，进入死循环。  
### Functions    
* modifier （修饰符 = visibility修饰符 + 其他类型修饰符（synchronize）） 
* return type  
* name of the method  
* list of parameters  
唯一不能省的是函数名  
note 1 : What uniquely identifies a function?  
AN: function name + the list of parameter types  

note 2: 
Order of parameter types  
参数类型不同，顺序不同，叫做overloading ， 是可以存在的， 不会产生歧义。  

note 3:  
return type cannot be used to identify which function to use.  

  
  

取整
Is Prime Number [JAVA]() 
string concatenation  
取反 补码加1  
arithmetic shift right  
logical shift right (not consider anything, just fills in from the left with 0s)  
Type Conversion
哥德巴赫猜想 （JAVA） 
3. Array
Calculate the maximum value of an array  (Java)
增强for循环 
for ( 声明语句 : 表达式）//声明新的局部变量，该变量的类型必须和数组元素的类型匹配，作用于限定在循环语句块，其值与此时数组元素的值相等。）  
Integer.MIN_VALUE;  
max = (max > i) ? max : i  
  
为什么（串行）搜索极限是nlogn  
N个元素的N！种可能排列只需要log(n!)就排查完了 log(n!)~nlogn
   https://www.zhihu.com/question/24516934   
为什么堆排比快排快  

   （并行）搜索极限是O(log^2n)  Bitonic sorter 和 Batcher odd-even mergesort    

   
   
   
      
试听01   
1.Sorting Alogorithms  
  1.1 Selection Sort [JAVA](https://github.com/xu9449/Interesting-Algorithm-_-Java/blob/master/Laioffer%20Code/selectionSort)  
  
    1.1.2 Fibonacci （JAVA）  
    1.1.3 Use 3 stacks to implement sorting   
  1.2 Merge Sort （JAVA） 
    1.2.1 e.g. A1B2C3D4 -> ABCD 1234 (JAVA)
    1.2.2 e.g. ABCD1234 -> A1B2C3D4 (JAVA)  
  1.3 Quick Sort
     
      
6.Heap & Graph Search Algorithm   
  6.1 introduce Heap (binary heap)  
  Build a heap   
  [MinHeap] (https://github.com/xu9449/JAVA-Algorithm/blob/master/Laioffer%20Code/minHeap)  
    6.1.1 insert ()  
    6.1.2 pop () 
    无论插入或删除都从队尾做文章  
    6.1.3 update（）不太常见  
    heapify(heapsort)(java)
    slower than quicksort, its worst-case(O(n log n) , in-place algorith, but it is  not a stable sort.  
   Q1. Find the smallest k elements from an unsorted array of size n. (Java)  
   O(nlogn)    
   min heap vs. max heap  
   
   

Welcome to the JAVA wiki!  
# JAVA Study  
##基础知识  
1.  [笔记](基础1笔记)  
1.1 Primive Types    
1.2 Operators and Precedence      
2.  [笔记](基础2笔记)   
2.1 Conditional  
2.2 Loop  
2.3 Functions      
3.  [笔记](基础3笔记)  
3.1 Array  
3.1.1 1-D Array  
3.1.2 Quiz  
3.1.3 2D Array  
3.1.4 Quiz  
3.2 Main Function  
3.3 The object-Oriented paradigm in Java  
3.4 Java "Hello World" 2: The more you should know
4.  [笔记](基础4笔记)  
4.1 Stacks and Heaps  
4.2 Java Parameter Passing  
4.3 Variables and their scopes  
4.4 Objects, references, and null  
4.5 Array vs. objects  
5. [笔记](基础5笔记)  
5.1 Sorting Algorithms  
6. [笔记](基础6笔记)  
6.1 Sorting Algorithms(QuickSort)    
6.3 Rainbow sort()  
7.  [笔记](基础7笔记)  
7.1 Recursion, Queue, Stack  
7.2 [a^b的四种方式](a^b)  
8. [笔记](基础8笔记)  
8.1 Queue & Linked List  
9. [笔记](LinkedList)  
9.1 LinkedList （未完待续）
10. [笔记](基础10笔记)
10.1 Binary Search  
11. [笔记](基础11笔记)  







    
##正式内容    
1. [笔记](正式1笔记)  
2. [笔记](正式2笔记)  
[PracticeClass2： Classes, objects, and references II](练习2笔记)
3. [笔记](正式3笔记)    
3.1 Queue & Stack    
17. [笔记](正式17笔记)  
18. [笔记](正式18笔记)      
18.1 Recursion II 
18.2 practice problems [笔记](正式练习18)  
15 Practice class 15  
15.1 [笔记](PC15)  
16. [OOD4](笔记)   
```
### Practice class 12  
介绍java doc     
（1）Interface
e.p Queue （双头加减数据）  
<E> 范型    
super interface  
blocking  为thread作准备  
为什么是有个known？  父母已知 孩子未知  
Method Summary 最有用  
（2） 类  
e.p LinkedList  
Java 不允许多继承（不可extends 多class） 允许implement 多 interfaces  
为什么继承多个类会有问题？  菱形继承   
为什么interface可以？ interface没有实现  （即使是print 一定是个虚函数）  
什么是虚函数？  （未知）  
声明一个函数，parameter用interface要比implement好的多  
范型可以是类也可以是interface  
interface不可以被new  
两边的范型不可以不同  （必须字面相同，不会分析继承关系）  
为什么将类型声明成interface？  （Programming against interface）  
1） More flexible    
能打印多种implement  
2） More extensible  



 
  
```

```  
Practice Class 15 Integers and strings  
most significant bit  
there is no unsigned type in Java  
负数  用补码  
三步 1） 正数写出来 2）按位取反  3）加一  
为什么叫2的补码？  正负相加得 1后面32个零  
取反不加一  1的补码 反过来是32个1  
求出源码之后不可考虑符号位  
为什么不能直接改符号位？  只有加法器  没有减法器    
移位   
左移 一种  右移 两种  
>>> vs. >>  
signed  shift 补1  arithmetical  
unsigned shift 补0  logical 
 哪个更接近除以2  signed 算数右移
unsigned 直接变成正了    
Example  :  
向-无穷大取整 还是-1  右移大概是相当于 /2 /3  
Autoboxing and unboxing  
Primitive type Vs. Wrapper class  
Immutable  
能用基本数据类型 最好不用 wrapper class  （Extra Overhead）  
每次加一个新的object  
Autoboxing  
自动的类型转化  
能够把基本数据类型转化为autoclass  基本类型转化为带wrapper的  
Unboxing  
相反  
immutable 不容易出错  
所有的算数运算都是只能作用于基本类型    
“==”可以作用于类  两端都是类 比的是地址 一端是基本数据类型 要unboxing  
为何两个都是类 127 的时候“==”比的是地址 都是true  “128”  false  
dirty  constant pool 地址是相等的 -128 到 127 超过了要create一个object  
int[] vs. integer[]可以转换  
int[] array  integer[] array 不可以转换  
Comparators revisited  
---  
“==” 慎用  
== 不可以比较两个 integer  
正确  
1） return i1.compareTo(i2);  
2)  if(i1.equals(i2)){} .equals 比的是value  
3)  if( i1.intValue() == i2.intValue()){}  
4 -if(i1 < i2).. if(i1>i2) return 1; return 0  （推荐）
Bad:  
return i1 - i2 (不可以解决overflow 问题）   
Strings  
---  
final  
offset开始到count之后的数  
Creat string  
常量池  
new string 就不相等  
编译的时候做（两个string相加） 为什么？  
主要用处 ： 大公司的code有行数限制  一行太长了  变成两个   
char 【】array转化为string 直接new string 就可以传过去  
Immutability  
string。length() vs array.length  
为什么array 是成员变量 string 是成员函数  其他事size？ 历史遗留问题  
concatenate string  只要有一边是string 就用string形式加法  转化另一边  
时间复杂度 concat create 一个新的string object 相单于从内部新建 char array  所以for loop  
m + n  
  
Converting Number to /from Strings  
string si = i + "";

wrapper classs  
si = integer.toString();  
si String.valueOf(integer); 更安全 帮你检查null return null  
  
Chars and substring  
为什么offset dirty  
前闭后开  
  
string-builder  string-buffer  
  
Class 16 . 
char/Int Conversation . 

class 17 . 
inheritance . 
extends person 扩展  不管 public和private都继承的  

 


 