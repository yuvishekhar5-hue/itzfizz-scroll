# Contains Duplicate

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Easy |
| **Language** | cpp |
| **Solved On** | December 30, 2026 |
| **Link** | [View Problem](https://leetcode.com/problems/contains-duplicate/) |
| **Runtime** | 85 ms |
| **Memory** | 112.9 MB |

## Problem Description

<p>Given an integer array <code>nums</code>, return <code>true</code> if any value appears <strong>at least twice</strong> in the array, and return <code>false</code> if every element is distinct.</p>

<p>&nbsp;</p>
<p><span class="float-right -my-0.5 ml-2 inline-flex select-none items-center" data-example-lang-controls=""><span role="group" class="inline-flex h-6 items-center rounded-sd-md bg-sd-muted p-0.5" data-example-lang-toggle=""><button type="button" aria-pressed="true" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-sd-border bg-sd-background text-sd-foreground" fdprocessedid="gfmitr">Original</button><button type="button" aria-pressed="false" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-transparent text-sd-muted-foreground hover:text-sd-foreground" fdprocessedid="peuzo">C++</button></span></span><strong class="example">Example 1:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">nums = [1,2,3,1]</span></p>

<p><strong>Output:</strong> <span class="example-io">true</span></p>

<p><strong>Explanation:</strong></p>

<p>The element 1 occurs at the indices 0 and 3.</p>
</div>

<p><strong class="example">Example 2:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">nums = [1,2,3,4]</span></p>

<p><strong>Output:</strong> <span class="example-io">false</span></p>

<p><strong>Explanation:</strong></p>

<p>All elements are distinct.</p>
</div>

<p><strong class="example">Example 3:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">nums = [1,1,1,3,3,4,3,2,4,2]</span></p>

<p><strong>Output:</strong> <span class="example-io">true</span></p>
</div>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
	<li><code>-10<sup>9</sup> &lt;= nums[i] &lt;= 10<sup>9</sup></code></li>
</ul>


##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: All Possible Easy Solution with single line code || c++
**Author**: [@vishal_k78](https://leetcode.com/vishal_k78/)
**Upvotes**: 2103 👍
**Link**: [View Original Post](https://leetcode.com/problems/contains-duplicate/solutions/2728722/)

---

# Try to code by yourself by listing Approach \uD83E\uDD7A.

**Brute Force** : Idea behind code
* Make nested loop , generate all possible pair 
* Put a condition if both of the number generate in a pair are same
In this approach only the unique pair will be formed becouse outerloop is running from 0 to n - 1, and inner loop will start from one value extra from previous loop value ( which make it to run n*(n+1)/2 ) . if we are matching each and every pair of vector , then possibly we can compare if any of them have same value then return true. else at end of nested form loop return false.
```
// Brute Force
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {
        bool flag = false;
        for(int i =0;i<nums.size();i++){
            for(int j=i+1;j<nums.size();j++){
                if(nums[i] == nums[j]) return true;
            }
        }
        return flag;
    }
};
```
###### Complexity
- Time complexity: $$O((n*(n+1))/2)$$ \u2248 $$O(n^2)$$
- Space complexity: $$O(1)$$
<br/>

**Shorted Approach** : Idea behind code
* sort the array.
* linearly traverse , find if there is any of the number and its greater one are equal or not

```
// Shorted Approach
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {
        sort(nums.begin(),nums.end());
        bool flag = false;
        for(int i =0;i<nums.size()-1;i++){
            if(nums[i] == nums[i+1]) return true;
        }
        return flag;
    }
};
```
###### Complexity
- Time complexity: $$O(n*log(n))$$
- Space complexity: $$O(1)$$
<br/>

**Set Approach** : Idea behind code
* Set only don\'t contain duplicate elment .
* If the size of set if less than  the original vector then it contain duplicate element.

* For your set approach, time complexity can be reduced from O(nlogn) to O(n) using an unordered_set. Regular set uses trees with O(logn) insert, but unordered_sets use hashing for O(1). :)
```
// Set Approach
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {
        return nums.size() > set<int>(nums.begin(),nums.end()).size();
    }
};
```
###### Complexity
- Time complexity: $$O(n*log(n))$$
- Space complexity: $$O(n)$$
<br/>

**Map** : Idea behind code
* traverse vector and count frequency using any data structure.
* Iterate through data structure to find if the frequency is beyond 1.

```
// Contains Duplicate
  class Solution {
  public:
      bool containsDuplicate(vector<int>& nums) {
          map<int,int> mp;
          for(auto i : nums) mp[i]++;
          bool flag = false;
          for(auto i : mp){
              if(i.second >= 2) return true;
          }
          return flag;
      }
  };
```
###### Complexity
- Time complexity: $$O(n*log(n))$$
- Space complexity: $$O(n)$$

**Hashmap** : Idea behind code
* traverse vector and count frequency using any data structure.
* Iterate through data structure to find if the frequency is beyond 1.
* same as above but difference is that it will be in `O(n)`

```
// Contains Duplicate
  class Solution {
  public:
      bool containsDuplicate(vector<int>& nums) {
          unordered_map<int,int> mp;
          for(auto i : nums) mp[i]++;
          bool flag = false;
          for(auto i : mp){
              if(i.second >= 2) return true;
          }
          return flag;
      }
  };
```
###### Complexity
- Time complexity: $$O(n)$$
- Space complexity: $$O(n)$$

**My Opinion**
It depend on situation which Complexity is best for you.

Happy coding, Please do upvote this post.

![image](https://assets.leetcode.com/users/images/5ce11bf6-0db9-4239-bbb9-dfe5d76443f3_1666346629.9681695.gif)


</details>
