```
int finbo (int n) { 
    if（n == 0) {
       return 0;
    } else if (n ==1) {  
   return 1;
}
return fibo(n-1) + fibo(n-2);
}
```

Time = O(2^n)  
Space : How many memory does it cost along its active path?  (Call Stack)
时间 每一个节点  
空间 每一层 空间之和  
