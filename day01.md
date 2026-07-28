# day01 LeetCode 1.两数之和
## 题目难度：简单
### 题目描述
给定一个整数数组 nums 和一个整数目标值 target，请你在该数组中找出 和为目标值 target 的那两个整数，并返回它们的数组下标。
你可以假设每种输入只会对应一个答案，并且你不能使用两次相同的元素。

### 解题思路
使用哈希表存储遍历过的数字和对应下标，遍历过程中计算需要配对的数字，若哈希表中存在该数字则直接返回两个下标，时间复杂度O(n)。

### C++完整代码
```cpp
#include <unordered_map>
#include <vector>
using namespace std;

class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> map;
        for(int i = 0; i < nums.size(); i++){
            int cur = nums[i];
            int need = target - cur;
            if(map.find(need) != map.end()){
                return {map[need], i};
            }
            map[cur] = i;
        }
        return {};
    }
};
