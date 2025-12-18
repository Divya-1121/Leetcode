// Dutch National Flag Question - Sort an Array of 0's, 1's and 2's //

import java.util.* ;
import java.io.*;
public class Solution {
    public static void sortArray(ArrayList<Integer> arr, int n) {
        int low =0, mid = 0 , high = n-1;
        while(mid <= high){
            if(arr.get(mid) == 0){
                swap(arr,low,mid);
                low++;
                mid++;
            }
            else if(arr.get(mid) == 1){
                mid++;
            }
            else
            {
                swap(arr,mid,high);
                high--;
            }
        }
    }
    
  private static void swap(ArrayList<Integer> arr, int i, int j) {
        int temp = arr.get(i);
        arr.set(i, arr.get(j));
        arr.set(j, temp);
    }

}
