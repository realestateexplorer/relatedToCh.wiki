### copilot
[github.com/copilot](https://github.com/copilot)


## 1. Arrays & Hashing

### [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)
Given an integer array nums, return true if any value appears at least twice in the array, and return false if every element is distinct.
***
BRUT FORCE
***
    public class Solution {
        public bool HasDuplicate(int[] nums) {
            for (int i = 0; i < nums.Length; i++) {
                for (int j = i + 1; j < nums.Length; j++) {
                    if (nums[i] == nums[j]) {
                        return true;
                    }
                }
            }
            return false;
        }
    }
***
Sorting
***
    public class Solution {
        public bool HasDuplicate(int[] nums) {
            Array.Sort(nums);
            for (int i = 1; i < nums.Length; i++) {
                if (nums[i] == nums[i - 1]) {
                    return true;
                }
            }
            return false;
        }
    }
Hash Set
***
HashSet<int> set = new HashSet<int>();
set.Contains(x)
***

    public class Solution {
        public bool ContainsDuplicate(int[] nums) {
            HashSet<int> set = new HashSet<int>();
        
            foreach (int x in nums){
                if (set.Contains(x)) return true;
                set.Add(x);
            }
            return false;
        }
    }
Hash Set Length
***

    public class Solution {
         public bool HasDuplicate(int[] nums) {
             return new HashSet<int>(nums).Count < nums.Length;
         }
     }

***
### [Valid Anagram](https://leetcode.com/problems/valid-anagram/)
Given two strings s and t, return true if t is an anagram of s, and false otherwise.

An Anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.
1. Sorting
***
    public class Solution {
        public bool IsAnagram(string s, string t) {
            if (s.Length != t.Length) {
                return false;
            }

            char[] sSort = s.ToCharArray();
            char[] tSort = t.ToCharArray();
            Array.Sort(sSort);
            Array.Sort(tSort);
            return sSort.SequenceEqual(tSort);
        }
    }
***
Hash Table
Dictionary<char, int> sCounts = new Dictionary<char, int>();
sCounts[s[i]] = 1 + (sCounts.ContainsKey(s[i]) ? sCounts[s[i]] : 0);
***
    public class Solution {
        public bool IsAnagram(string s, string t) {
           if (s.Length != t.Length) {
                return false;
           }

            Dictionary<char, int> countS = new Dictionary<char, int>();
            Dictionary<char, int> countT = new Dictionary<char, int>();
            for (int i = 0; i < s.Length; i++) {
                countS[s[i]] = countS.GetValueOrDefault(s[i], 0) + 1;
                countT[t[i]] = countT.GetValueOrDefault(t[i], 0) + 1;
            }
            return countS.Count == countT.Count && !countS.Except(countT).Any();
        }
    }

3. Hash Table (Optimal)
***
     public class Solution {
         public bool IsAnagram(string s, string t) {
             if (s.Length != t.Length) {
                 return false;
             }

             int[] count = new int[26];
             for (int i = 0; i < s.Length; i++) {
                 count[s[i] - 'a']++;
                 count[t[i] - 'a']--;
             }

             foreach (int val in count) {
                 if (val != 0) {
                     return false;
                 }
             }
             return true;
         }
     }

### [Two Sum](https://leetcode.com/problems/two-sum/)
Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

You can return the answer in any order.

1. Brute Force
***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            for (int i = 0; i < nums.Length; i++) {
                for (int j = i + 1; j < nums.Length; j++) {
                    if (nums[i] + nums[j] == target) {
                        return new int[]{i, j}; 
                    }
                }
            }
            return new int[0]; 
        }
    }

2. Sorting
***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            List<int[]> A = new List<int[]>();
            for (int idx = 0; idx < nums.Length; idx++) {
                A.Add(new int[]{nums[idx], idx});
            }

            A.Sort((a, b) => a[0].CompareTo(b[0]));

            int i = 0, j = nums.Length - 1;
            while (i < j) {
                int cur = A[i][0] + A[j][0];
                if (cur == target) {
                    return new int[]{
                        Math.Min(A[i][1], A[j][1]), 
                        Math.Max(A[i][1], A[j][1])
                    };
                } else if (cur < target) {
                    i++;
                } else {
                    j--;
                }
            }
            return new int[0];
        }
    }

3. Hash Map (Two Pass)
***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            // val -> index
            Dictionary<int, int> indices = new Dictionary<int, int>();  

            for (int i = 0; i < nums.Length; i++) {
                indices[nums[i]] = i;
            }

            for (int i = 0; i < nums.Length; i++) {
                int diff = target - nums[i];
                if (indices.ContainsKey(diff) && indices[diff] != i) {
                    return new int[]{i, indices[diff]};
                }
            }

            return new int[0];
        }
    }
Hash Map (One Pass)
***
Dictionary<int, int> indices = new Dictionary<int, int>();
indices.ContainsKey(diff)
***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            Dictionary<int, int> prevMap = new Dictionary<int, int>();

            for (int i = 0; i < nums.Length; i++) {
                var diff = target - nums[i];
                if (prevMap.ContainsKey(diff)) {
                    return new int[] {prevMap[diff], i};
                }
                prevMap[nums[i]] = i;
            }
            return null;
        }
    }

***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            Dictionary<int, int> indices = new Dictionary<int, int>();

            for (int i = 0; i < nums.Length; i++) {
                var diff = target - nums[i];
                if (indices.ContainsKey(diff)) {
                    return new int[] {indices[diff], i};
                }
                indices[nums[i]] = i;
            }
            return null;
        }
    }

### [Group Anagrams](https://leetcode.com/problems/group-anagrams/)
Given an array of strings strs, group the anagrams together. You can return the answer in any order.

An Anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.
***
var groups = new Dictionary<string, IList<string>>();
char[] hash = new char[26];
***
    public class Solution {
        public IList<IList<string>> GroupAnagrams(string[] strs) {
            var groups = new Dictionary<string, IList<string>>();

            foreach (string s in strs) {
                char[] hash = new char[26];
                foreach (char c in s) {
                    hash[c - 'a']++;
                }
            
               string key = new string(hash);
                if (!groups.ContainsKey(key)) {
                    groups[key] = new List<string>();
                }
                groups[key].Add(s);
            }
            return groups.Values.ToList();
       }
    }

### [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
Given an integer array nums and an integer k, return the k most frequent elements. You may return the answer in any order.
***

    int[] arr = new int[k];
    var dict = new Dictionary<int, int>();
***

    public class Solution {
       public int[] TopKFrequent(int[] nums, int k) {
            int[] arr = new int[k];
            var dict = new Dictionary<int, int>();
            for (int i = 0; i < nums.Length; i++)
            {
                if (dict.ContainsKey(nums[i]))
                {
                    dict[nums[i]]++;
                }
                else
                {
                    dict.Add(nums[i], 1);    
                }
            }
        
            var pq = new PriorityQueue<int, int>();
            foreach (var key in dict.Keys)
            {
                pq.Enqueue(key, dict[key]);
                if (pq.Count > k) pq.Dequeue();
            }
            int i2 = k;
            while (pq.Count > 0) {
                arr[--i2] = pq.Dequeue();
            }
            return arr;
        }
    }

### [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)
Given an integer array nums, return an array answer such that answer[i] is equal to the product of all the elements of nums except nums[i].

The product of any prefix or suffix of nums is guaranteed to fit in a 32-bit integer.

You must write an algorithm that runs in O(n) time and without using the division operation.
***
    int[] res = new int[nums.Length];    
***
    public class Solution {
        public int[] ProductExceptSelf(int[] nums) {
            int prefix = 1, postfix = 1;
            int[] res = new int[nums.Length];        
        
            for(int i = 0; i < nums.Length; i++){
                res[i] = prefix;
                prefix *= nums[i];             
            }
        
            for(int i = nums.Length-1; i>=0; i--){
                res[i] *= postfix;
                postfix *= nums[i];          
            }
            return res;
        }
    }

### [Encode and Decode Strings](https://www.lintcode.com/problem/659/)
Design an algorithm to encode a list of strings to a string. The encoded string is then sent over the network and is decoded back to the original list of strings.

Please implement encode and decode
***
    return string.Concat(strs.SelectMany(s=>  $"{s.Length}#{s}"));
    var res = new List<string>();
    int.TryParse(s.Substring(i, j-i), out var len);
***
    public class Codec {

       public string encode(IList<string> strs) {
          return string.Concat(strs.SelectMany(s=>  $"{s.Length}#{s}"));
       }

       public IList<string> decode(string s) {
          var res = new List<string>();
    
          var i = 0;
          while (i < s.Length) {
             var j = i;
             while (s[j] != '#') {
                ++j;
             }

             int.TryParse(s.Substring(i, j-i), out var len);
             j++;
             res.Add(s.Substring(j, len));
             i = j + len;
          }

          return res;
       }
    }

### [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)
Given an unsorted array of integers nums, return the length of the longest consecutive elements sequence.

You must write an algorithm that runs in O(n) time.
***
    public class Solution {
        public int LongestConsecutive(int[] nums) {
            if (nums.Length < 2) return nums.Length;
        
            var set = new HashSet<int>(nums);
            var longest = 0;
            foreach (var n in set)
            {
                if (!set.Contains(n-1))
                {
                    var length = 0;
                    while (set.Contains(n+length))
                    {
                        length++;
                        longest = Math.Max(longest, length);
                    }
                }
            }
        
            return longest;
        }
    }


## 2. Two Pointers

### [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
A phrase is a palindrome if, after converting all uppercase letters into lowercase letters and removing all non-alphanumeric characters, it reads the same forward and backward. Alphanumeric characters include letters and numbers.

Given a string s, return true if it is a palindrome, or false otherwise.
***
    public class Solution {
        public bool IsPalindrome(string s) {
            int left = 0;
            int right = s.Length - 1;

            while (left < right) {
                if (!char.IsLetterOrDigit(s[left])) {
                    left++;
                } else if (!char.IsLetterOrDigit(s[right])) {
                    right--;
                } else {
                    if (char.ToLower(s[left]) != char.ToLower(s[right])) {
                        return false;
                    }
                    left++;
                    right--;
                }
            }
            return true;
        }
    }

### [3Sum](https://leetcode.com/problems/3sum/)
Given an integer array nums, return all the triplets [nums[i], nums[j], nums[k]] such that i != j, i != k, and j != k, and nums[i] + nums[j] + nums[k] == 0.

Notice that the solution set must not contain duplicate triplets.
***
    public class Solution {
        public IList<IList<int>> ThreeSum(int[] nums) {
            List<IList<int>> res = new List<IList<int>>();
            int left, right;
            Array.Sort(nums);
        
            for(int i = 0; i < nums.Length; i++){
                if(i > 0 && nums[i] == nums[i-1]){
                    continue;
                }
            
                left = i+1;
                right = nums.Length-1;
            
                while(left < right){
                    if(nums[i] + nums[left] + nums[right] > 0){
                        right--;                    
                    }else if(nums[i] + nums[left] + nums[right] < 0){
                        left++;
                    }else {
                        res.Add(new List<int> {nums[i], nums[left], nums[right]});
                        left++;
                        while(nums[left] == nums[left-1] && left < right){
                            left++;
                        }
                    }
                }
            }
            return res;
        }
    }

### [Container With Most Water](https://leetcode.com/problems/container-with-most-water/)
You are given an integer array height of length n. There are n vertical lines drawn such that the two endpoints of the ith line are (i, 0) and (i, height[i]).

Find two lines that together with the x-axis form a container, such that the container contains the most water.

Return the maximum amount of water a container can store.

Notice that you may not slant the container.
***
    public class Solution {
        public int MaxArea(int[] height) {
            int res = 0, area = 0, left = 0, right = height.Length-1;
        
            while (left < right){
           
                area = (Math.Min(height[left], height[right])) * (right - left);
                res = Math.Max(area, res);
            
                if(height[left] < height[right]){
                    left++;
                }else{
                    right--;
                }
            
            }
            return res;
        }
    }


## 3 Sliding Window
### [Best Time to Buy And Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)
You are given an array prices where prices[i] is the price of a given stock on the ith day.

You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock.

Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.

***

    public class Solution {
        public int MaxProfit(int[] prices) {
            int maxProfit = 0;
            int minPrice = prices[0];

            for (int i = 1; i < prices.Length; i++) {
                int currPrice = prices[i];
                minPrice = Math.Min(minPrice, currPrice);
                maxProfit = Math.Max(maxProfit, currPrice - minPrice);
            }
            return maxProfit;
        }
    }

### [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
Longest Substring Without Repeating Characters
https://leetcode.com/problems/longest-substring-without-repeating-characters/

Given a string s, find the length of the longest substring without repeating characters.
***

    public class Solution {
        public int LengthOfLongestSubstring(string s) {
            int leftPointer = 0, rightPointer = 0, maxLength = 0;
            HashSet<int> chars = new HashSet<int>();

            while (rightPointer < s.Length) {
                char currChar = s[rightPointer];
                if (chars.Contains(currChar)) { // Move left pointer until all duplicate chars removed
                    chars.Remove(s[leftPointer]);
                    leftPointer++;
                } else {
                    chars.Add(currChar);
                    maxLength = Math.Max(maxLength, rightPointer - leftPointer + 1);
                    rightPointer++;
                }
            }
            return maxLength;
        }
    }

### [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)
You are given a string s and an integer k. You can choose any character of the string and change it to any other uppercase English character. You can perform this operation at most k times.

Return the length of the longest substring containing the same letter you can get after performing the above operations.
***
    public class Solution {
        public int CharacterReplacement(string s, int k) {
            int left = 0, maxLength = 0;
            int mostFrequentLetterCount = 0; // Count of most frequent letter in the window
            int[] charCounts = new int[26]; // Counts per letter

            for (int right = 0; right < s.Length; right++) {
                charCounts[s[right] - 'A']++;
                mostFrequentLetterCount = Math.Max(mostFrequentLetterCount, charCounts[s[right] - 'A']);

                int lettersToChange = (right - left + 1) - mostFrequentLetterCount;
                if (lettersToChange > k) { // Window is invalid, decrease char count and move left pointer
                    charCounts[s[left] - 'A']--;
                    left++;
                }

                maxLength = Math.Max(maxLength, (right - left + 1));
            }
            return maxLength;
        }
    }

### [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)
Given two strings s and t of lengths m and n respectively, return the minimum window substring of s such that every character in t (including duplicates) is included in the window. If there is no such substring, return the empty string "".

The testcases will be generated such that the answer is unique.
***
    public class Solution
    {

        public string MinWindow(string s, string t)

        {
            if (string.IsNullOrEmpty(t)) return string.Empty;

            var countT = new Dictionary<char, int>();
            var window = new Dictionary<char, int>();

            foreach (var c in t)
            {
                AddCharToDictionary(c, countT);
            }

            var have = 0;
            var need = countT.Count;
            var left = 0;
            var res = new[] { -1, -1 };
            var resultLength = int.MaxValue;
            for (var right = 0; right < s.Length; right++)
            {
                var c = s[right];
                AddCharToDictionary(c, window);

                if (countT.ContainsKey(c) && window[c] == countT[c]) have++;

                while (have == need)
                {
                    // update our result
                    var windowSize = right - left + 1;
                    if (windowSize < resultLength)
                    {
                        res = new[] { left, right };
                        resultLength = windowSize;
                    }

                    // pop from the left of our window
                    window[s[left]]--;
                    if (countT.ContainsKey(s[left]) && window[s[left]] < countT[s[left]])
                    {
                        have--;
                    }

                    left++;
                }
            }

            return resultLength == int.MaxValue
               ? string.Empty
               : s.Substring(res[0], res[1] - res[0] + 1);
        }

        private void AddCharToDictionary(char c, IDictionary<char, int> dict)
        {
            if (dict.ContainsKey(c)) dict[c]++;
            else dict.Add(c, 1);
        }
    }

## 4. Stack

### [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)
Given a string s containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.

An input string is valid if:

Open brackets must be closed by the same type of brackets.
Open brackets must be closed in the correct order.
Every close bracket has a corresponding open bracket of the same type.
***
    public class Solution {
        public bool IsValid(string s) {
            var stack = new Stack<char>();
            var pairs = new Dictionary<char, char>() {
                [')'] = '(',
                [']'] = '[',
                ['}'] = '{'
            };

            foreach (char c in s) {
                if (!pairs.ContainsKey(c)) {
                    stack.Push(c);
                } else if (stack.Count == 0 || stack.Pop() != pairs[c]) {
                    return false;
                }
            }

            return stack.Count == 0;
        }
    }

## 5. Binary Search
### [Find Minimum In Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)
Suppose an array of length n sorted in ascending order is rotated between 1 and n times. For example, the array nums = [0,1,2,4,5,6,7] might become:

[4,5,6,7,0,1,2] if it was rotated 4 times.
[0,1,2,4,5,6,7] if it was rotated 7 times.
Notice that rotating an array [a[0], a[1], a[2], ..., a[n-1]] 1 time results in the array [a[n-1], a[0], a[1], a[2], ..., a[n-2]].

Given the sorted rotated array nums of unique elements, return the minimum element of this array.

You must write an algorithm that runs in O(log n) time.
***
    public class Solution {
        public int FindMin(int[] nums) {
            int left = 0, right = nums.Length - 1;
            while (left <= right) {
                if (nums[left] <= nums[right]) {
                    return nums[left];
                }
                int mid = (left + right) / 2;
                if (nums[mid] >= nums[left]) {
                    left = mid + 1;
                }
                else {
                    right = mid;
                }
            }
            return 0;
        }
    }

### [Search In Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/)
There is an integer array nums sorted in ascending order (with distinct values).

Prior to being passed to your function, nums is possibly rotated at an unknown pivot index k (1 <= k < nums.length) such that the resulting array is [nums[k], nums[k+1], ..., nums[n-1], nums[0], nums[1], ..., nums[k-1]] (0-indexed). For example, [0,1,2,4,5,6,7] might be rotated at pivot index 3 and become [4,5,6,7,0,1,2].

Given the array nums after the possible rotation and an integer target, return the index of target if it is in nums, or -1 if it is not in nums.

You must write an algorithm with O(log n) runtime complexity.
***
    public class Solution {
        public int Search(int[] nums, int target) {
            int low = 0;
            int high = nums.Length - 1;
        
            while(low <= high) {
                var mid = (low + high) / 2;
            
                if(nums[mid] == target) {
                    return mid;
                } else if(nums[low] <= nums[mid]) {
                    if(target > nums[mid] ||  target < nums[low]) 
                        low = mid + 1;
                    else high = mid - 1;
                } else {
                    if(target < nums[mid] || target > nums[high]) 
                        high = mid - 1;
                    else low = mid + 1;
                }
            }
        
        
            return -1;
        }
    }

## 6. Linked List
### [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)
Given the head of a singly linked list, reverse the list, and return the reversed list.
***
    /**
     * Definition for singly-linked list.
     * public class ListNode {
     *     public int val;
     *     public ListNode next;
     *     public ListNode(int val=0, ListNode next=null) {
     *         this.val = val;
     *         this.next = next;
     *     }
     * }
     */
    public class Solution
    {
        public ListNode ReverseList(ListNode head)
        {
            ListNode prev = null, curr = head;

            while (curr != null)
            {
                var temp = curr.next;
                curr.next = prev;
                prev = curr;
                curr = temp;
            }
            return prev;
        }
    }
### [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)


You are given the heads of two sorted linked lists list1 and list2.

Merge the two lists in a one sorted list. The list should be made by splicing together the nodes of the first two lists.

Return the head of the merged linked list.
***
    /**
     * Definition for singly-linked list.
     * public class ListNode {
     *     public int val;
     *     public ListNode next;
     *     public ListNode(int val=0, ListNode next=null) {
     *         this.val = val;
     *         this.next = next;
     *     }
     * }
     */
    public class Solution {
        public ListNode MergeTwoLists(ListNode list1, ListNode list2) {
            var dummy = new ListNode();
            var tail = dummy;
        
            while(list1 is not null && list2 is not null) {
                if(list1.val < list2.val) {
                    tail.next = list1;
                    list1 = list1.next;
                }
                else {
                    tail.next = list2;
                    list2 = list2.next;
                }
                tail = tail.next;
            }
        
            if(list1 is not null)
                tail.next = list1;
            else if(list2 is not null)
                tail.next = list2;
        
            return dummy.next;
        }
    }

## 7. Trees
### [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/)
Given the root of a binary tree, invert the tree, and return its root.
***
    /**
     * Definition for a binary tree node.
     * public class TreeNode {
     *     public int val;
     *     public TreeNode left;
     *     public TreeNode right;
     *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
     *         this.val = val;
     *         this.left = left;
     *         this.right = right;
     *     }
     * }
     */
    public class Solution
    {
        public TreeNode InvertTree(TreeNode root)
        {
            if (root == null) return null;

            var tmp = root.left;
            root.left = root.right;
            root.right = tmp;

            InvertTree(root.left);
            InvertTree(root.right);

            return root;
        }
    }
### [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)
Given the root of a binary tree, return its maximum depth.

A binary tree's maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.
***
    /**
     * Definition for a binary tree node.
     * public class TreeNode {
     *     public int val;
     *     public TreeNode left;
     *     public TreeNode right;
     *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
     *         this.val = val;
     *         this.left = left;
     *         this.right = right;
     *     }
     * }
     */
    public class Solution
    {
        public int MaxDepth(TreeNode root)
        {
            if (root == null) return 0;

            return 1 + Math.Max(MaxDepth(root.left), MaxDepth(root.right));
        }
    }

### [Same Tree](https://leetcode.com/problems/same-tree/)
Given the roots of two binary trees p and q, write a function to check if they are the same or not.

Two binary trees are considered the same if they are structurally identical, and the nodes have the same value.
***
    /**
     * Definition for a binary tree node.
     * public class TreeNode {
     *     public int val;
     *     public TreeNode left;
     *     public TreeNode right;
     *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
     *         this.val = val;
     *         this.left = left;
     *         this.right = right;
     *     }
     * }
     */
    public class Solution {
        public bool IsSameTree(TreeNode p, TreeNode q) {
            if (p == null || q == null)
                return p == q;
        
            return
                p.val == q.val &&
                IsSameTree(p.left, q.left) &&
                IsSameTree(p.right, q.right);
        }
    }
### [Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/)
Given the roots of two binary trees root and subRoot, return true if there is a subtree of root with the same structure and node values of subRoot and false otherwise.

A subtree of a binary tree tree is a tree that consists of a node in tree and all of this node's descendants. The tree tree could also be considered as a subtree of itself.
***
    /**
     * Definition for a binary tree node.
     * public class TreeNode {
     *     public int val;
     *     public TreeNode left;
     *     public TreeNode right;
     *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
     *         this.val = val;
     *         this.left = left;
     *         this.right = right;
     *     }
     * }
     */
    public class Solution {
        public bool IsSubtree(TreeNode root, TreeNode subRoot) {
            if (root == null) return root == subRoot;
            if (root.val == subRoot?.val && IsSameTree(root, subRoot)) return true;

            return IsSubtree(root.left, subRoot) || IsSubtree(root.right, subRoot);
        }

        public bool IsSameTree(TreeNode p, TreeNode q) {
            if (p == null || q == null) return p == q;

            return p.val == q.val 
                && IsSameTree(p.left, q.left) 
                && IsSameTree(p.right, q.right);
        }
    }


## 8. Tries
## 9. Heap / Priority Queue
## 10. Backtracking
## 11. Graphs
## 12. Advanced Graphs
## 13. 1-D Dynamic Programming
## 14. 2-D Dynamic Programming

## 15. Bit Manipulation
### [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/)
Write a function that takes the binary representation of an unsigned integer and returns the number of '1' bits it has (also known as the Hamming weight).

Note:

Note that in some languages, such as Java, there is no unsigned integer type. In this case, the input will be given as a signed integer type. It should not affect your implementation, as the integer's internal binary representation is the same, whether it is signed or unsigned.
In Java, the compiler represents the signed integers using 2's complement notation. Therefore, in Example 3, the input represents the signed integer. -3.
***
    public class Solution {
        public int HammingWeight(uint n) {
            var binary = Convert.ToString(n, 2);
            var hammingWeight = 0;
            for (int i = 0; i < binary.Length; i++)
            {
                hammingWeight += binary[i] - '0';
            }
            return hammingWeight;
        }
    }
[Contains Duplicate](https://github.com/realestateexplorer/relatedToCh/wiki#contains-duplicate)
### Contains Duplicate | Easy |  
### Valid Anagram | Easy |  
### Two Sum | Easy |  
### Group Anagrams | Medium |  
### Top K Frequent Elements | Medium |  
### Encode and Decode Strings | Medium |  
### Product of Array Except Self | Medium |  
### Valid Sudoku | Medium |
  
You are given a a 9 x 9 Sudoku board board. A Sudoku board is valid if the following rules are followed:

Each row must contain the digits 1-9 without duplicates.
Each column must contain the digits 1-9 without duplicates.
Each of the nine 3 x 3 sub-boxes of the grid must contain the digits 1-9 without duplicates.
Return true if the Sudoku board is valid, otherwise return false
Note: A board does not need to be full or be solvable to be valid.
***
    public class Solution {
        public bool IsValidSudoku(char[][] board) {
            for (int row = 0; row < 9; row++) {
                HashSet<char> seen = new HashSet<char>();
                for (int i = 0; i < 9; i++) {
                    if (board[row][i] == '.') continue;
                    if (seen.Contains(board[row][i])) return false;
                    seen.Add(board[row][i]);
                }
            }
        
            for (int col = 0; col < 9; col++) {
                HashSet<char> seen = new HashSet<char>();
                for (int i = 0; i < 9; i++) {
                    if (board[i][col] == '.') continue;
                    if (seen.Contains(board[i][col])) return false;
                    seen.Add(board[i][col]);
                }
            }
        
            for (int square = 0; square < 9; square++) {
                HashSet<char> seen = new HashSet<char>();
                for (int i = 0; i < 3; i++) {
                    for (int j = 0; j < 3; j++) {
                        int row = (square / 3) * 3 + i;
                        int col = (square % 3) * 3 + j;
                        if (board[row][col] == '.') continue;
                        if (seen.Contains(board[row][col])) return false;
                        seen.Add(board[row][col]);
                    }
                }
            }
        
            return true;
        }
    }
### Longest Consecutive Sequence | Medium |  
### Valid Palindrome | Easy |  
### Two Sum II Input Array Is Sorted | Medium |  
### 3Sum | Medium |  
### Container With Most Water | Medium |  
### Trapping Rain Water | Hard |
1. Brute Force
public class Solution {
    public int Trap(int[] height) {
        if (height == null || height.Length == 0) {
            return 0;
        }
        int n = height.Length;
        int res = 0;

        for (int i = 0; i < n; i++) {
            int leftMax = height[i];
            int rightMax = height[i];

            for (int j = 0; j < i; j++) {
                leftMax = Math.Max(leftMax, height[j]);
            }
            for (int j = i + 1; j < n; j++) {
                rightMax = Math.Max(rightMax, height[j]);
            }

            res += Math.Min(leftMax, rightMax) - height[i];
        }

        return res;
    }
}
2. Prefix & Suffix Arrays
public class Solution {
    public int Trap(int[] height) {
        int n = height.Length;
        if (n == 0) {
            return 0;
        }

        int[] leftMax = new int[n];
        int[] rightMax = new int[n];

        leftMax[0] = height[0];
        for (int i = 1; i < n; i++) {
            leftMax[i] = Math.Max(leftMax[i - 1], height[i]);
        }

        rightMax[n - 1] = height[n - 1];
        for (int i = n - 2; i >= 0; i--) {
            rightMax[i] = Math.Max(rightMax[i + 1], height[i]);
        }

        int res = 0;
        for (int i = 0; i < n; i++) {
            res += Math.Min(leftMax[i], rightMax[i]) - height[i];
        }
        return res;
    }
}
3. Stack
public class Solution {
    public int Trap(int[] height) {
        if (height.Length == 0) {
            return 0;
        }

        Stack<int> stack = new Stack<int>();
        int res = 0;

        for (int i = 0; i < height.Length; i++) {
            while (stack.Count > 0 && height[i] >= height[stack.Peek()]) {
                int mid = height[stack.Pop()];
                if (stack.Count > 0) {
                    int right = height[i];
                    int left = height[stack.Peek()];
                    int h = Math.Min(right, left) - mid;
                    int w = i - stack.Peek() - 1;
                    res += h * w;
                }
            }
            stack.Push(i);
        }
        return res;
    }
}
4. Two Pointers
public class Solution {
    public int Trap(int[] height) {
        if (height == null || height.Length == 0) {
            return 0;
        }

        int l = 0, r = height.Length - 1;
        int leftMax = height[l], rightMax = height[r];
        int res = 0;
        while (l < r) {
            if (leftMax < rightMax) {
                l++;
                leftMax = Math.Max(leftMax, height[l]);
                res += leftMax - height[l];
            } else {
                r--;
                rightMax = Math.Max(rightMax, height[r]);
                res += rightMax - height[r];
            }
        }
        return res;
    }
}

### Best Time to Buy And Sell Stock | Easy |  
### Longest Substring Without Repeating Characters | Medium |  
Given a string s, find the length of the longest substring without duplicate characters.

A substring is a contiguous sequence of characters within a string.

Example 1:

Input: s = "zxyzxyz"

Output: 3
Explanation: The string "xyz" is the longest without duplicate characters.

Example 2:

Input: s = "xxxx"

Output: 1
Constraints:

0 <= s.length <= 1000
s may consist of printable ASCII characters.
1. Brute Force
public class Solution {
    public int LengthOfLongestSubstring(string s) {
        int res = 0;
        for (int i = 0; i < s.Length; i++) {
            HashSet<char> charSet = new HashSet<char>();
            for (int j = i; j < s.Length; j++) {
                if (charSet.Contains(s[j])) {
                    break;
                }
                charSet.Add(s[j]);
            }
            res = Math.Max(res, charSet.Count);
        }
        return res;
    }
}
2. Sliding Window
public class Solution {
    public int LengthOfLongestSubstring(string s) {
        HashSet<char> charSet = new HashSet<char>();
        int l = 0;
        int res = 0;

        for (int r = 0; r < s.Length; r++) {
            while (charSet.Contains(s[r])) {
                charSet.Remove(s[l]);
                l++;
            }
            charSet.Add(s[r]);
            res = Math.Max(res, r - l + 1);
        }
        return res;
    }
}
3. Sliding Window (Optimal)
public class Solution {
    public int LengthOfLongestSubstring(string s) {
        Dictionary<char, int> mp = new Dictionary<char, int>();
        int l = 0, res = 0;
        
        for (int r = 0; r < s.Length; r++) {
            if (mp.ContainsKey(s[r])) {
                l = Math.Max(mp[s[r]] + 1, l);
            }
            mp[s[r]] = r;
            res = Math.Max(res, r - l + 1);
        }
        return res;
    }
}
### Longest Repeating Character Replacement | Medium |
You are given a string s consisting of only uppercase english characters and an integer k. You can choose up to k characters of the string and replace them with any other uppercase English character.

After performing at most k replacements, return the length of the longest substring which contains only one distinct character.

Example 1:

Input: s = "XYYX", k = 2

Output: 4
Explanation: Either replace the 'X's with 'Y's, or replace the 'Y's with 'X's.

Example 2:

Input: s = "AAABABB", k = 1

Output: 5
Constraints:

1 <= s.length <= 1000
0 <= k <= s.length
1. Brute Force
public class Solution {
    public int CharacterReplacement(string s, int k) {
        int res = 0;
        for (int i = 0; i < s.Length; i++) {
            Dictionary<char, int> count = new Dictionary<char, int>();
            int maxf = 0;
            for (int j = i; j < s.Length; j++) {
                if (count.ContainsKey(s[j])) {
                    count[s[j]]++;
                } else {
                    count[s[j]] = 1;
                }
                maxf = Math.Max(maxf, count[s[j]]);
                if ((j - i + 1) - maxf <= k) {
                    res = Math.Max(res, j - i + 1);
                }
            }
        }
        return res;
    }
}
2. Sliding Window
public class Solution {
    public int CharacterReplacement(string s, int k) {
        int res = 0;
        HashSet<char> charSet = new HashSet<char>(s);

        foreach (char c in charSet) {
            int count = 0, l = 0;
            for (int r = 0; r < s.Length; r++) {
                if (s[r] == c) {
                    count++;
                }

                while ((r - l + 1) - count > k) {
                    if (s[l] == c) {
                        count--;
                    }
                    l++;
                }

                res = Math.Max(res, r - l + 1);
            }
        }
        return res;
    }
}
3. Sliding Window (Optimal)
public class Solution {
    public int CharacterReplacement(string s, int k) {
        Dictionary<char, int> count = new Dictionary<char, int>();
        int res = 0;

        int l = 0, maxf = 0;
        for (int r = 0; r < s.Length; r++) {
            if (count.ContainsKey(s[r])) {
                count[s[r]]++;
            } else {
                count[s[r]] = 1;
            }
            maxf = Math.Max(maxf, count[s[r]]);

            while ((r - l + 1) - maxf > k) {
                count[s[l]]--;
                l++;
            }
            res = Math.Max(res, r - l + 1);
        }

        return res;
    }
}
### Permutation In String | Medium |
You are given two strings s1 and s2.

Return true if s2 contains a permutation of s1, or false otherwise. That means if a permutation of s1 exists as a substring of s2, then return true.

Both strings only contain lowercase letters.

Example 1:

Input: s1 = "abc", s2 = "lecabee"

Output: true
Explanation: The substring "cab" is a permutation of "abc" and is present in "lecabee".

Example 2:

Input: s1 = "abc", s2 = "lecaabee"

Output: false
Constraints:

1 <= s1.length, s2.length <= 1000
1. Brute Force
public class Solution {
    public bool CheckInclusion(string s1, string s2) {
        char[] s1Arr = s1.ToCharArray();
        Array.Sort(s1Arr);
        string sortedS1 = new string(s1Arr);

        for (int i = 0; i < s2.Length; i++) {
            for (int j = i; j < s2.Length; j++) {
                char[] subStrArr = s2.Substring(i, j - i + 1).ToCharArray();
                Array.Sort(subStrArr);
                string sortedSubStr = new string(subStrArr);

                if (sortedSubStr == sortedS1) {
                    return true;
                }
            }
        }
        return false;
    }
}
2. Hash Table
public class Solution {
    public bool CheckInclusion(string s1, string s2) {
        Dictionary<char, int> count1 = new Dictionary<char, int>();
        foreach (char c in s1) {
            if (count1.ContainsKey(c)) {
                count1[c]++;
            } else {
                count1[c] = 1;
            }
        }

        int need = count1.Count;
        for (int i = 0; i < s2.Length; i++) {
            Dictionary<char, int> count2 = new Dictionary<char, int>();
            int cur = 0;
            for (int j = i; j < s2.Length; j++) {
                char c = s2[j];
                if (count2.ContainsKey(c)) {
                    count2[c]++;
                } else {
                    count2[c] = 1;
                }

                if (!count1.ContainsKey(c) || count1[c] < count2[c]) {
                    break;
                }

                if (count1[c] == count2[c]) {
                    cur++;
                }

                if (cur == need) {
                    return true;
                }
            }
        }
        return false;
    }
}
3. Sliding Window
public class Solution {
    public bool CheckInclusion(string s1, string s2) {
        if (s1.Length > s2.Length) {
            return false;
        }

        int[] s1Count = new int[26];
        int[] s2Count = new int[26];
        for (int i = 0; i < s1.Length; i++) {
            s1Count[s1[i] - 'a']++;
            s2Count[s2[i] - 'a']++;
        }

        int matches = 0;
        for (int i = 0; i < 26; i++) {
            if (s1Count[i] == s2Count[i]) {
                matches++;
            }
        }

        int l = 0;
        for (int r = s1.Length; r < s2.Length; r++) {
            if (matches == 26) {
                return true;
            }

            int index = s2[r] - 'a';
            s2Count[index]++;
            if (s1Count[index] == s2Count[index]) {
                matches++;
            } else if (s1Count[index] + 1 == s2Count[index]) {
                matches--;
            }

            index = s2[l] - 'a';
            s2Count[index]--;
            if (s1Count[index] == s2Count[index]) {
                matches++;
            } else if (s1Count[index] - 1 == s2Count[index]) {
                matches--;
            }
            l++;
        }

        return matches == 26;
    }
}

### Minimum Window Substring | Hard |  
### Sliding Window Maximum | Hard |  
### Valid Parentheses | Easy |
You are given a string s consisting of the following characters: '(', ')', '{', '}', '[' and ']'.

The input string s is valid if and only if:

Every open bracket is closed by the same type of close bracket.
Open brackets are closed in the correct order.
Every close bracket has a corresponding open bracket of the same type.
Return true if s is a valid string, and false otherwise.

Example 1:

Input: s = "[]"

Output: true
Example 2:

Input: s = "([{}])"

Output: true
Example 3:

Input: s = "[(])"

Output: false
Explanation: The brackets are not closed in the correct order.

Constraints:

1 <= s.length <= 1000
1. Brute Force
public class Solution {
    public bool IsValid(string s) {
        while (s.Contains("()") || s.Contains("{}") || s.Contains("[]")) {
            s = s.Replace("()", "");
            s = s.Replace("{}", "");
            s = s.Replace("[]", "");
        }
        return s == "";
    }
}
2. Stack
public class Solution {
    public bool IsValid(string s) {
        Stack<char> stack = new Stack<char>();
        Dictionary<char, char> closeToOpen = new Dictionary<char, char> {
            { ')', '(' },
            { ']', '[' },
            { '}', '{' }
        };

        foreach (char c in s) {
            if (closeToOpen.ContainsKey(c)) {
                if (stack.Count > 0 && stack.Peek() == closeToOpen[c]) {
                    stack.Pop();
                } else {
                    return false;
                }
            } else {
                stack.Push(c);
            }
        }
        return stack.Count == 0;
    }
}
### Min Stack | Medium | 
Design a stack class that supports the push, pop, top, and getMin operations.

MinStack() initializes the stack object.
void push(int val) pushes the element val onto the stack.
void pop() removes the element on the top of the stack.
int top() gets the top element of the stack.
int getMin() retrieves the minimum element in the stack.
Each function should run in 
O
(
1
)
O(1) time.

Example 1:

Input: ["MinStack", "push", 1, "push", 2, "push", 0, "getMin", "pop", "top", "getMin"]

Output: [null,null,null,null,0,null,2,1]

Explanation:
MinStack minStack = new MinStack();
minStack.push(1);
minStack.push(2);
minStack.push(0);
minStack.getMin(); // return 0
minStack.pop();
minStack.top();    // return 2
minStack.getMin(); // return 1
Constraints:

-2^31 <= val <= 2^31 - 1.
pop, top and getMin will always be called on non-empty stacks.
1. Brute Force
public class MinStack {
    private Stack<int> stack;

    public MinStack() {
        stack = new Stack<int>();
    }
    
    public void Push(int val) {
        stack.Push(val);
    }
    
    public void Pop() {
        stack.Pop();
    }
    
    public int Top() {
        return stack.Peek();
    }
    
    public int GetMin() {
        Stack<int> tmp = new Stack<int>();
        int mini = stack.Peek();

        while (stack.Count > 0) {
            mini = System.Math.Min(mini, stack.Peek());
            tmp.Push(stack.Pop());
        }
        
        while (tmp.Count > 0) {
            stack.Push(tmp.Pop());
        }
        
        return mini;
    }
}
2. Two Stacks
public class MinStack {
    
    private Stack<int> stack;
    private Stack<int> minStack;

    public MinStack() {
        stack = new Stack<int>();
        minStack = new Stack<int>();
    }

    public void Push(int val) {
        stack.Push(val);
        val = Math.Min(val, minStack.Count == 0 ? val : minStack.Peek());
        minStack.Push(val);
    }

    public void Pop() {
        stack.Pop();
        minStack.Pop();
    }

    public int Top() {
        return stack.Peek();
    }

    public int GetMin() {
        return minStack.Peek();
    }
}
3. One Stack
public class MinStack {
    private long min;
    private Stack<long> stack;

    public MinStack() {
        stack = new Stack<long>();
    }

    public void Push(int val) {
        if (stack.Count == 0) {
            stack.Push(0L);
            min = val;
        } else {
            stack.Push(val - min);
            if (val < min) min = val;
        }
    }

    public void Pop() {
        if (stack.Count == 0) return;

        long pop = stack.Pop();

        if (pop < 0) min -= pop;
    }

    public int Top() {
        long top = stack.Peek();
        return top > 0 ? (int)(top + min) : (int)(min);
    }

    public int GetMin() {
        return (int)min;
    }
} 
### Evaluate Reverse Polish Notation | Medium |  
### Generate Parentheses | Medium |  
### Daily Temperatures | Medium |  
### Car Fleet | Medium |  
### Largest Rectangle In Histogram | Hard |  
### Binary Search | Easy |  
### Search a 2D Matrix | Medium |  
### Koko Eating Bananas | Medium |  
### Find Minimum In Rotated Sorted Array | Medium |  
### Search In Rotated Sorted Array | Medium |  
### Time Based Key Value Store | Medium |  
### Median of Two Sorted Arrays | Hard |  
### Reverse Linked List | Easy |  
### Merge Two Sorted Lists | Easy |  
### Linked List Cycle | Easy |  
### Reorder List | Medium |  
### Remove Nth Node From End of List | Medium |  
### Copy List With Random Pointer | Medium |  
### Add Two Numbers | Medium |  
### Find The Duplicate Number | Medium |  
### LRU Cache | Medium |  
### Merge K Sorted Lists | Hard |  
### Reverse Nodes In K Group | Hard |  
### Invert Binary Tree | Easy |  
### Maximum Depth of Binary Tree | Easy |  
### Diameter of Binary Tree | Easy |  
### Balanced Binary Tree | Easy |  
### Same Tree | Easy |  
### Subtree of Another Tree | Easy |  
### Lowest Common Ancestor of a Binary Search Tree | Medium |  
### Binary Tree Level Order Traversal | Medium |  
### Binary Tree Right Side View | Medium |  
### Count Good Nodes In Binary Tree | Medium |  
### Validate Binary Search Tree | Medium |  
### Kth Smallest Element In a Bst | Medium |  
### Construct Binary Tree From Preorder And Inorder Traversal | Medium |  
### Binary Tree Maximum Path Sum | Hard |  
### Serialize And Deserialize Binary Tree | Hard |  
### Kth Largest Element In a Stream | Easy |  
### Last Stone Weight | Easy |  
### K Closest Points to Origin | Medium |  
### Kth Largest Element In An Array | Medium |  
### Task Scheduler | Medium |  
### Design Twitter | Medium |  
### Find Median From Data Stream | Hard |  
### Subsets | Medium |  
### Combination Sum | Medium |  
### Combination Sum II | Medium |  
### Permutations | Medium |  
### Subsets II | Medium |  
### Word Search | Medium |  
### Palindrome Partitioning | Medium |  
### Letter Combinations of a Phone Number | Medium |  
### N Queens | Hard |  
### Implement Trie Prefix Tree | Medium |  
### Design Add And Search Words Data Structure | Medium |  
### Word Search II | Hard |  
### Number of Islands | Medium |  
### Max Area of Island | Medium |  
### Clone Graph | Medium |  
### Walls And Gates | Medium |  
### Rotting Oranges | Medium |  
### Pacific Atlantic Water Flow | Medium |  
### Surrounded Regions | Medium |  
### Course Schedule | Medium |  
### Course Schedule II | Medium |  
### Graph Valid Tree | Medium |  
### Number of Connected Components In An Undirected Graph | Medium |  
### Redundant Connection | Medium |  
### Word Ladder | Hard |  
### Network Delay Time | Medium |  
### Reconstruct Itinerary | Hard |  
### Min Cost to Connect All Points | Medium |  
### Swim In Rising Water | Hard |  
### Alien Dictionary | Hard |  
### Cheapest Flights Within K Stops | Medium |  
### Climbing Stairs | Easy |  
### Min Cost Climbing Stairs | Easy |  
### House Robber | Medium |  
### House Robber II | Medium |  
### Longest Palindromic Substring | Medium |  
### Palindromic Substrings | Medium |  
### Decode Ways | Medium |  
### Coin Change | Medium |  
### Maximum Product Subarray | Medium |  
### Word Break | Medium |  
### Longest Increasing Subsequence | Medium |  
### Partition Equal Subset Sum | Medium |  
### Unique Paths | Medium |  
### Longest Common Subsequence | Medium |  
### Best Time to Buy And Sell Stock With Cooldown | Medium |  
### Coin Change II | Medium |  
### Target Sum | Medium |  
### Interleaving String | Medium |  
### Longest Increasing Path In a Matrix | Hard |  
### Distinct Subsequences | Hard |  
### Edit Distance | Medium |  
### Burst Balloons | Hard |  
### Regular Expression Matching | Hard |  
### Maximum Subarray | Medium |  
### Jump Game | Medium |  
### Jump Game II | Medium |  
### Gas Station | Medium |  
### Hand of Straights | Medium |  
### Merge Triplets to Form Target Triplet | Medium |  
### Partition Labels | Medium |  
### Valid Parenthesis String | Medium |  
### Insert Interval | Medium |  
### Merge Intervals | Medium |  
### Non Overlapping Intervals | Medium |  
### Meeting Rooms | Easy |  
### Meeting Rooms II | Medium |  
### Minimum Interval to Include Each Query | Hard |  
### Rotate Image | Medium |  
### Spiral Matrix | Medium |  
### Set Matrix Zeroes | Medium |  
### Happy Number | Easy |  
### Plus One | Easy |  
### Pow(x, n) | Medium |  
### Multiply Strings | Medium |  
### Detect Squares | Medium |  
### Single Number | Easy |  
### Number of 1 Bits | Easy |  
### Counting Bits | Easy |  
### Reverse Bits | Easy |  
### Missing Number | Easy |  
### Sum of Two Integers | Medium |  
### Reverse Integer
