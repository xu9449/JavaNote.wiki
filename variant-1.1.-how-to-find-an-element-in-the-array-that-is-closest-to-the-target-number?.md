== 
when you only have two elements left in the valid range, then you need to check whether the left choice or the right choice is the answer.    
```
public int binarySearch(int[] array, int left, int right, int target) {
        if (array == null || array.length == 0) {
            return -1;
        }
        while (left < right - 1) { // 留两个值
            int mid = left + (right - left) / 2;
            if (array[mid] == target) {
                return mid;

            } else if (array[mid] < target) {
                left = mid;
            } else {
                right = mid;
            }

        }

        if (Math.abs(array[left] - target) <= Math.abs(array[right] - target))
            return left;
        else
            return right;

    }


```
