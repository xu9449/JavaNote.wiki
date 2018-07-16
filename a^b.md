> `   public long power1(int a, int b){ `  
> `long res = 1;  `  
>  `for (int i = 0; i < b; i++) {`  
>     `res *= a;  `  
>     `}    `  
>  `return res;  `  
>  ` }  `
      
Time = O(b) Space = O(1)

> public long power2(int a, int b){  
> if (b == 0){  
> return 1;  
> }   
> return a * power2(a, b -1);  
> }  

Time = O(b) Space O(b) 

> public long power3(int a, int b){  
> if (b == 0){  
> return 1;  
> }  
> if(b%2 == 0){  
> return power(a, b/2)*pwer3(a,b/2);  
> }else{  
> return power3(a, b/2)*power3(a,b/2)*a;  
> }  
> }
Time = O(b) Space = O(logb)  
   
> public long power4(int a, int b){  
> if(b == 0){  
> return 1;  
> }  
> long half = power4(a, b/2);  
> if (b%2 == 0){
> return half*half;  
> }else{  
> return half *half*a;
> }
> }
> }  
Time = O(log b) Space = O(log b)

