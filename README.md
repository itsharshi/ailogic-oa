mcq answers:

Q1) B
Q2) B
Q3) B
Q4) A
Q5) B 
Q6) B
Q7) B
Q8) B
Q9) B
Q10 ) B
Q11) B
Q12 ) B
Q13) B
Q14) Bs
Q15) B
Q16) B
Q17) B
Q18) D
Q19) B
Q20) B 


DSA: 

Q1) FIND MIN_ NUMS 

def find_min(nums):
    low = 0
    high = len(nums)-1
    
    while low<high: 
        mid = (low + high) // 2
        
        if nums[mid]>nums[high]:
            low = mid +1 
        else: 
            high = mid 
            
    return nums[low]

Q2) Longest Substring Without Repeating Characters

def longest_substring(s:str)-> int:
    char_map = {}
    max_length = 0
    start = 0 
    
    for end in range(len(s)):
        
        if s[end] in char_map and char_map[s[end]] >= start: 
            start = char_map[s[end]]+1
            
        char_map[s[end]]= end
        max_length = max(max_length, end - start +1)
        
    return max_length

Q3) Next Permutation


def next_permutation(nums)-> None: 
    
    n = len(nums)
    i = n-1 
    
    while i>=0 and nums[i] >= nums[i+1]:
        i=i-1
        
    if i >=0:
        j= n-1 
        while nums[j]<=nums[i]:
            j=j-1
        nums[i],nums[j] = nums[j], nums[i]
        
    l=i+1
    r=n-1
    while l<r:
        nums[l],nums[r]= nums[r], nums[l]
        l=l+1
        r=r-1
    