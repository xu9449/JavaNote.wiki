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
