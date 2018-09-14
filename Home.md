Note to be collect   
基础课01  
看教案补齐内容  
  
基础课02   
什么时候 for 循环和 while 循环不一样  
出现 continue 不等价
continue 跳过当前循环节  

   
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
  
``` . 

```   
0913 ood 1 . 
什么是很好的code  
先理解清楚很简单的几个点，  理解 换位思考   
1）首先做对  
2）站在code使用者去看待这个code ，写出来的大部分的code 有什么作用的  
大部分是被调用的功能接口  用户到底是谁？ 其实是别人的或者自己的程序   
API binary search input？   
用户只知道 inout array 和 target  
不知道 begin 和 end  
3）站在将来的角度 对程序进行审查    
可扩展性  
最终扩展你的code的可能不是你自己    
Interface 怎么把握API  
2.1 Basic Concepts  
Class and Object  
final 简化流程  但是考虑到 如果保留很长时间 存在修改的可能  
static  class层面的一个属性  
联系usecase联系assumption  
2.2 Data Encapsulation 封装性  
internal implement  
多个member field 来表达  
更容易改它 要藏起来   
public 基本就是method  对于这些api 严肃对待  
  
2.3 Inheritance, Interface, Abstract Class  
interface 不涉及具体实现情况  
定义interface 专注于   不要思考怎么实现  
没法引入 instance  
阅读abstract class （ ）  
abstracr clsass 不能实例化， 不能new  
 

