Solution1:    
```

```
solution2 (标答):  
```
    public int lastOccur(int[] array, int target) {
        if (array == null || array.length == 0) {
            return -1;
        }
        int left = 0;
        int right = array.length - 1;
        while (left < right - 1) { // 留两个值
            int mid = left + (right - left) / 2;
            if (array[mid] <= target) {
                left = mid;
            } else {
                right = mid;
            }
        }

        if (array[right] == target) {
                return right;
            } else if (array[left] == target) {
                return left;
            }



        return -1;
        }  
```  
注意 后面对两个数的处理是在于 while 循环之后，否则进入无限循环