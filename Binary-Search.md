# Classic Binary Search     
``` 
public class Solution {
 public int binarySearch (int[] array, int target) {
        if (array.length == 0 || array == null) {
            return -1;
        }
        int left = 0;
        int right = array.length - 1;
        int mid = 0;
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
} . 
```   
Time O(logn)   
Space O (logn) . 
  
---  
  
## Variant 1.0 Apply binary search in 2D space   
Solution 1:   
两个binary search   
Time O(logmn)  
Solution2:     
将其换为一维，然后进行binary search  
Time O（log mn）  
  
## Follow up：  
1. Leetcode - 240 Search a 2D Matrix II
https://leetcode.com/problems/search-a-2d-matrix-ii/    
一个while 循环   
2. 三维矩阵  

## Variant 1.1 Closest to the target  
```   
public class Solution {
  public int closest(int[] array, int target) {
        if (array == null || array.length == 0) {
            return -1;
        }
        int left = 0;
        int right = array.length - 1;
        while (left < right - 1) { 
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
        { return left;
        }
        else{
            return right;
        }
    }
}
```
此处注意left 和 right 边界条件，因为需要留两个元素，所以 while（left < right - 1）  
Time: O (logn)  

## Variant 1.2 First Occurrence  
## Variant 1.3 Last Occurence    
## Variant 1.4 k elements closest    
```  
public class Solution {
  public int[] kClosest(int[] array, int target, int k) {
        if (k == 0) {
            return new int[0];
        }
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
        while (left < right - 1) { 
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
  }   
```    
Time: O(log(n) + k)  
Variant 1.5  
smallest element that is larger than a target number  
```
public class Solution {
  public int smallestElementLargerThanTarget(int[] array, int target) {
    if (array == null || array.length == 0) {
      return -1;
    }
    int result = binarySearch(array, target);   
    return result;
  }  
  public int binarySearch(int[] array, int target) {
    int left = 0;
    int right = array.length - 1;
    int mid = left; 
    while (left < right - 1) {
    mid = left + (right - left) / 2; 
    if (array[mid] > target) {
      right = mid;
    }
    if (array[mid] <= target) {
      left = mid;
    }
    }
    
    if (array[mid] < target) {
      return -1;
    }else if (array[mid] == target) {
      return mid + 1;}
      else return mid;  
  }
}
// 死循环
// 判断错误
```  
Time: O(logn)  


