# 704 Binary Search
## Problem: 
Given an array of integers nums which is sorted in ascending order, and an integer target, write a function to search target in nums. If target exists, then return its index. Otherwise, return -1.
You must write an algorithm with O(log n) runtime complexity.
## Example:
Example 1:
Input: nums = [-1,0,3,5,9,12], target = 9
Output: 4
Explanation: 9 exists in nums and its index is 4

Example 2:
Input: nums = [-1,0,3,5,9,12], target = 2
Output: -1
Explanation: 2 does not exist in nums so return -1
## Approach:
1. No for loops
2. left=0, right=nums.lenght-1 , mid=left+(right-left)/2
3. nums[mid]==target => mid
4. nums[mid]<target => left=mid+1
5. nums[mid]>target => right=mid-1
#### Time Complexity : O(log n)
#### Space Complexity : O(1)
## Java Solution:
```java
class Solution {
    public int search(int[] nums, int target) {
        int left=0;
        int right=nums.length-1;
        while (left<=right){
            int mid=left+ (right-left)/2;
            if(nums[mid]==target){
                return mid;
            }
            else if(nums[mid]<target){
                left=mid+1;
            }
            else{
                right=mid-1;
            }
        }
        return -1;
}
}
```
## Dry Output:
```
Index => 0 1 2 3 4 5
nums=> [-1 0 3 5 9 12]
Target =9 
left=0, right =5
mid=0+(5-0)/2=0+2=2
if (nums[mid])3==9 =>NO

else if 3<9 =>YES
left=2+1=3

mid=3+(5-3)/2=3+1=4
if (nums[mid])9==9 =>YES 
return mid=4
```
## Output:
4
 
 
