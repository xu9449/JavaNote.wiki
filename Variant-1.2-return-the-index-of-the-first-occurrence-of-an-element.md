Solution  
```
public int binarySearch(int[] array, int left, int right, int target) {
        if (array == null || array.length == 0) {
            return -1;
        }
        while (left < right - 1) { // 留两个值
            int mid = left + (right - left) / 2;
            if (array[mid] == target) {
                right = mid;

            } else if (array[mid] < target) {
                left = mid;// left = mid + 1 也是对的
            } else {
                right = mid; // right = mid - 1 
            }

        }

        if ()
            return left;
        else if ()
            return right;
        else return -1;

```