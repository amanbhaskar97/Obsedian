Given an integer array `nums`, return `true` if any value appears **at least twice** in the array, and return `false` if every element is distinct.

### Brute Force

### Sorting
Sort the array and then compare adjacent members.

```
public boolean containsDuplicate(int[] nums) {
	Arrays.sort(nums);
	for(int i=0;i<nums.length-1;i++){
		if(nums[i]==nums[i+1]) return true;
	}
	return false;
}
```

Time - O(n log n)
Space - O(1)

### Optimal HashSet
Iterate and add the number in HashSet, if its already present return true

```
public boolean containsDuplicate(int[] nums) {
        Set<Integer> seen = new HashSet<>();
        for(int num:nums){
            if(!seen.add(num)) return true;
        }
        return false;
    }
```

Time - O(n)
Space - O(n)