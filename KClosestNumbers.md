Solution1: (失败）  
```
public int[] KClosest(int[] array, int target, int k) {
        int[] result = new int[k];
        if (array == null || array.length == 0) {
            return result;
        }
        int idx =0;
        int left = 0;
        int right = array.length - 1;
        while (left < right - 1) { // 留两个值
            int mid = left + (right - left) / 2;
            if (array[mid] == target) {
                idx = mid;
                break;
            } else if (array[mid] < target){
                left = mid;
            } else {
                right = mid;
            }
        }

        if (Math.abs(array[right - target]) <= Math.abs(array[right] - target)) {
            idx = right;
        }else {
            idx = left;
        }

        int r = 0;
        int l = 0;
        result[0] = array[idx];
        for (int i = 1; i < k; i++) {


            if (idx == 0){
                r = idx +1;
                result[i] = array[r];
                
            }else if (idx == array.length - 1) {
                l = idx - 1;
                result[i] = array[l];
                idx --;
            }else{
                r = idx + 1;
                l = idx - 1;
                if (Math.abs(array[r] - array[idx]) <= Math.abs(array[l] - array[idx])){
                    result[i] = r;
                }else{
                    result[i] = l;
                }

            }
        }




        return result;
        }

```  


Solution2 (标答）：  
```  
public int[] KClosest(int[] array, int target, int k) {
        // 没审题，应该验证k == 0和 k == array.length
        if (k == 0) {
            return new int[0];
        }
        //此处应该分部分写function 更简洁 美观
        // left is the index of the largest smaller or equal element
        // right = left + 1
        int left = largestSmallerEqual(array, target);
        int right = left + 1;
        int[] result = new int[k];

        for (int i = 0; i < k; i++) {
            if (right >= array.length || left >= 0 && target - array[left] <= array[right] - target) {
                result[i] = array[left--];
            } else {
                result[i] = array[right++];
            }
        }
        return result;
    }

    private int largestSmallerEqual(int[]array, int target) {
        

        int idx =0;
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
            if (array[right] <= target){
                return right;
            }
            if (array[left] <= target){
                return left;
            }
            return -1;
        }

```