一维情况：  
```
    public int binarySearch(int[] array , int target) {
        if (array == null || array.length == 0){
            return -1;
        }
        int left = 0, right = array.length -1;
        while(left <= right){
            int mid = left + ( right - left)/2;
            if (array[mid] == target){
                return mid;
            }
            else if ( array[mid] > target) {
                right = mid - 1;
            } else {
                left = mid + 1;
            }

        }
        return -1;
    }

```

二维矩阵：
solution 1 : 
Time = O(log m + log n)  
solution 2 : 
将二维变为一维的  
index >> ( row, col )  
row = index / col 
col = index % col  
Time = log(mn)  


