```
public int aaa(int a, int b) {
   if (b == 0)  
      return 1;
   else
      return cal(a, b -1) * a;
}
```
Time O(b)  
Space = O(b)  

更好的solution：  
```
public int cal(int a, int b) {
   if (b == 0 || b == 1)  
      return a; // 可以不写 base 后面
   else
      int mid = b/2;
      return cal(a, mid) * cal(a,b - mid);
}
```
Time = O(b) ( 1 + 2 + 2^2 + ... 2^(logb) = O (b) )  
Space = O(log b)  

更好更好的solution ；  
```
public int cal(int a, int b) {
   if (b == 0)  
      return 1; // 可以不写 base 后面
   
      int mid = b/2;
      int temp = cal(a, mid);
      if(b %2 == 0)
      return temp *temp;
      else
      return temp*temp*a;
} 
```
Time = O (log b) 
space = O (log b)