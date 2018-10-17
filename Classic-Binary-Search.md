```public int binarySearch (int[] array, int target) {
        if (array.length == 0 || array == null) {
            return -1;
        }

        int left = 0;
        int right = array.length - 1;
        int mid = 0;

      //  if ( left < right ) {  此处应用while ，if 循环只可进行一次

       while ( left < right) {
            mid = left + (right - left)/2;
            if (array[mid] == target) {
                return mid;
            }
            else if (array[mid] > target) {  
                right = mid;
            }else
                left = mid;


        }

        return mid;
   }  
```  
Solution1: 
 问题 无法实现 当目标为队尾的时候 

解决方案 ： 不可以将right = mid；这样因为java 进位的问题，在最后的一位数永远也达不到，所以应该while（left <= right)  
且 right = mid + 1；

而且忘记了，如果没有找到数字，应返回 -1；

Solution2（标准）： 
```
public int binarySearch (int[] array, int target) {
        if (array.length == 0 || array == null) {
            return -1;
        }

        int left = 0;
        int right = array.length - 1;
        int mid = 0;

      //  if ( left < right ) {  此处应用while ，if 循环只可进行一次

       //while ( left < right) {
       while (left <= right ) {
            mid = left + (right - left) / 2;
            if (array[mid] == target) {
                return mid;
            }
            else if (array[mid] > target) {
                //right = mid;
                right = mid - 1;

            }else
                left = mid + 1;


        }

        return -1;
   }
```