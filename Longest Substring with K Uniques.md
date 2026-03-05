You are given a string s consisting only lowercase alphabets and an integer k. Your task is to find the length of the longest substring that contains exactly k distinct characters.

Note : If no such substring exists, return -1. 

Examples:
```
Input: s = "aabacbebebe", k = 3
Output: 7
Explanation: The longest substring with exactly 3 distinct characters is "cbebebe", which includes 'c', 'b', and 'e'.
```
```
Input: s = "aaaa", k = 2
Output: -1
Explanation: There's no substring with 2 distinct characters.
```
```
Input: s = "aabaaab", k = 2
Output: 7
Explanation: The entire string "aabaaab" has exactly 2 unique characters 'a' and 'b', making it the longest valid substring.
```
Constraints:
1 ≤ s.size() ≤ 105
1 ≤ k ≤ 26


```cpp
class Solution {
  public:
    int longestKSubstr(string &s, int k) {
    int n=s.length();
        int i=0, j=0, cnt=0, maxi=-1e9;
        int f[26]={0};

        for(; j<n; j++){
          if(f[s[j]-'a']==0){
            cnt++;
          }
          f[s[j]-'a']++;
          for(; i<n && cnt>k; i++){
            f[s[i]-'a']--;
            if(f[s[i]-'a']==0) cnt--;
          }
          if(cnt==k) maxi=max(maxi, j-i+1);
        }

        return maxi==-1e9?-1:maxi;      
    }
};
```
