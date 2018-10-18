Solution1:   
```
  public int[] binarySearchMatrix(int[][] array, int target) {
        int rows = array.length;
        int columns = array[0].length;
        int[] result = {-1, -1};
        for (int M = 0; M < rows; M++) {

            for (int N = 0; N < columns; N++) {
                if (array[M][N] == target) {
                    result[0] = M;
                    result[1] = N;

                }

            }
        }
        return result;
    }

```  
Time O(n^2)  Space O(1)    

Solution 2 : 
两个binary search  
findrows & findcols  

Solution3 :   
2D 转 1D   
```
    public int[] binarySearchMatrix(int[][] array, int target) {
        int rows = array.length;
        int columns = array[0].length;

        int left = 0;
        int right = rows * columns - 1;
        while (left <= right) {
            int mid = left + (right - left / 2);
            int row = right / rows;
            int col = right % rows;
            if (array[row][col] == target) {
                return new int[]{row, col};
            } else if (array[row][col] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;

            }
        }
return new int[] {-1, -1};
    }}  
```