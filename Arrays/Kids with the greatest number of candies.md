# 1431 Kids With the Greatest Number of Candies
## Problem:
There are n kids with candies. You are given an integer array candies, where each candies[i] represents the number of candies the ith kid has, and an integer extraCandies, denoting the number of extra candies that you have.
Return a boolean array result of length n, where result[i] is true if, after giving the ith kid all the extraCandies, they will have the greatest number of candies among all the kids, or false otherwise.
Note that multiple kids can have the greatest number of candies.
## Example:
Input: candies = [2,3,5,1,3], extraCandies = 3
Output: [true,true,true,false,true] 
Explanation: If you give all extraCandies to:
- Kid 1, they will have 2 + 3 = 5 candies, which is the greatest among the kids.
- Kid 2, they will have 3 + 3 = 6 candies, which is the greatest among the kids.
- Kid 3, they will have 5 + 3 = 8 candies, which is the greatest among the kids.
- Kid 4, they will have 1 + 3 = 4 candies, which is not the greatest among the kids.
- Kid 5, they will have 3 + 3 = 6 candies, which is the greatest among the kids.
## Approach:
1. Finding the maximum value of the candies
2. Creating an ArrayList of boolean data type 
3. Check the condition and return the result 
#### Time Complexity: 
            O(n)
#### Space Complexity:
            O(1)
## Java Solution:
```java
class Solution {
    public List<Boolean> kidsWithCandies(int[] candies, int extraCandies) {
        int max=0;
        for(int n:candies){
            if(max<n){
                max=n;
            }
        }
        ArrayList<Boolean> result= new ArrayList<>();
        for(int n:candies){
            if((n+extraCandies)>=max){
                result.add(true);
            }else{
                result.add(false);
            }
        }
        return result;
    }
}
```
## Dry Run :
candies=[2,3,5,1,3] , extracandies=3
max=0; 1st for loop
i=0: n=2 => 0<2(max<n) => max=2
i=1: n=3 => 2<3(max<n) => max=3
i=2: n=5 => 3<5(max<n) => max=5
i=3: n=1 => 5<1(max<n) => max=5
i=4: n=3 => 5<3*max<n) => max=5
2nd for loop: max=5 : (n+extracandies)>=5
i=0: n=2 => (2+3)>=5 => true
i=1: n=3 => (3+3)>=5 => true
i=2: n=5 => (5+3)>=5 => true
i=3: n=1 => (1+3)>=5 => false
i=4: n=3 => (3+3)>=5 => true
## Output:
result= [true,true,true,false,true]


 
