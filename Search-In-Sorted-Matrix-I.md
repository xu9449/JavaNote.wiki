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
