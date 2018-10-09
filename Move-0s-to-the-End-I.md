```
 public int[] moveZero(int[] array){

        if(array.length <= 1 || array == null ) {
            return array;
        }

        int L = 0, R = 0;
        for(int i = 0; i<array.length; i++){
            if(R < array.length-1) {
                R = i + 1;
            }
            if(array[L] == 0){
                if(array[R] != 0){
                    swap(array,L,R);

                }
                else{L--;}
            }
            L++;
        }
        return array;
    }
    public void swap(int[] array, int L, int R){
        int temp = array[R];
        array[R] = array[L];
        array[L] = temp;
    }
``` . 

Time O(n)
Space O(1) . 

标准答案  
---
public int[] moveZero(int[] array){

        if(array.length <= 1 || array == null ) {
            return array;
        }

    ****    int L = 0;
        int R = array.length - 1;
        while(L <= R) {
            if (array[L] != 0) {
                L++;
            } else if (array[R] == 0) {
                R -- ;

            }else {
                swap(array, L ++, R --);
            }
        }

        return array;
    }
    public void swap(int[] array, int L, int R){
        int temp = array[R];
        array[R] = array[L];
        array[L] = temp;
    }
Time O(n) 
Space O(1)  

**总结**：
比如 swap (array, L ++, R --)会在运行完function之后进行 ++ -- 运算，保证了代码整洁度，且设置左右向中点扫描方式减少了代码运算复杂度