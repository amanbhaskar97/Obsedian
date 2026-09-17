You are given an array of integers `nums` and an integer `target`, return _indices of the two numbers such that they add up to `target`_.

You may assume that each input would have **_exactly_ one solution**, and you may not use the _same_ element twice.

### Brute Force
compare each and every element with each other and then give the answer.

```
public int[] twoSum(int[] nums, int target) {
	for(int i=0;i<nums.length-1;i++){
		for(int j=i+1;j<nums.length;j++){
			if(nums[i]+nums[j]==target) return new int[]{i,j};
		}
	}
	return new int[]{-1,-1};
}
```
Time - O(n^2)
Space - O(1)

### Two Pointer
sort the array(keep the original index saved), take two pointer - one from start, one from end,
if(start+end>target) move end to left
else if(start+end<target) move start to right
else you got your answer
AND do this until start < end

```
public int[] twoSum(int[] nums,int targrt){
	int n = nums.length;
	int[][] arr = new int[n][2];
	for(int i=0;i<n;i++){
		arr[i][0]=nums[i];
		arr[i][1]=i;
	}
	Arrays.sort(arr, (a, b) -> Integer.compare(a[0], b[0]));
	
	int left=0,right=n-1;
	while(left<right){
		if(arr[left]+arr[right]==target) return new int[]{arr[left][1],arr[right][1]};
		else if(arr[left]+arr[right]<target) left++;
		else right--;
	}
	return new int[]{-1,-1};
}
```

Time - O(nlogn)
Space - O(n)

### Optimal HashMap
while iterating store each number in hashmap along with its compliment,
if the compliment is there, return the positions.

```
public int[] twoSum(int[] nums, int target) {
	Map<Integer,Integer> map = new HashMap<>();
	for(int i=0;i<nums.length;i++){
		int compliment=target-nums[i];
		if(map.containsKey(compliment)) return new int[]{map.get(complimet),i};
		map.put(nums[i],i);
	}
	return new int[]{-1,-1};
}
```

Time - O(n)
Space - O(n)