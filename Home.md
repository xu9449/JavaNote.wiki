Welcome to the JAVA wiki!
# Laioffer Coding Track
## 07/11 
### sorting algorithm


    public class SelectionSort{ //java
    public void selectionSort(int[] array){
      // corner case
      if ( array == null || array.length < 0){
        return ;
      }
      for ( int j =0; j <array.length; j++) {
        int minValueIndex = j;
        for(int i = j; i< array.length; i++){
          if (array[i] < array[minValueIndex]){
            minValueIndex = i;
          }
        }
        int temp = array[minValueIndex];
        array[minValueIndex] = array[j];
        array[j] = temp;
      }
        }  
     }    

