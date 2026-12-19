Given an integer array `nums`, return _an array_ `answer` _such that_ `answer[i]` _is equal to the product of all the elements of_ `nums` _except_ `nums[i]`.

The product of any prefix or suffix of `nums` is **guaranteed** to fit in a **32-bit** integer.

You must write an algorithm that runs in `O(n)` time and without using the division operation.

### Brute Force
For an index i, multiply every other element.

```
public int[] productExceptSelf(int[] nums) {
	int[] ans=new int[nums.length];
	for(int i=0;i<nums.length;i++){
		ans[i]=1;
		for(int j=0;j<nums.length;j++){
			if(i==j) continue;
			ans[i]*=nums[j];
		}
	}
	return ans;
}
```

Time - O(n^2)
Space - O(n)

### Division(not allowed)
Simple multiply each and every element to get the product of whole array and then divide the product by each index to get the required value for each index.

```
public int[] productExceptSelf(int[] nums) {
	int n = nums.length;
	int total = 1;
	int zeroCount = 0;
	for (int num : nums) {
		if (num == 0) zeroCount++;
		else total *= num;
	}
	int[] result = new int[n];
	for (int i = 0; i < n; i++) {
		if (zeroCount > 1) {
			result[i] = 0;
		} else if (zeroCount == 1) {
			result[i] = (nums[i] == 0) ? total : 0;
		} else {
			result[i] = total / nums[i];
		}
	}
	return result;
}
```

Time - O(n)
Space - O(n)

### Optimal Two Arrays
Have 2 arrays one product of all elements to a side.
At last multiply those 2 arrays to get answer.

```
public int[] productExceptSelf(int[] nums) {
        int larr[]=new int[nums.length];
        int rarr[]=new int[nums.length];
        larr[0]=1;
        for(int i=1;i<nums.length;i++){
            larr[i]=nums[i-1]*larr[i-1];
        }    
        rarr[nums.length-1]=1;  
        for(int i=nums.length-2;i>-1;i--){
            rarr[i]=nums[i+1]*rarr[i+1];
        }
        int result[]=new int[nums.length];
        for(int i=0;i<nums.length;i++){
            result[i]=larr[i]*rarr[i];
        }
        return result;
    }
```

Time - O(n)
Space - O(n)

### The Optimal One Array
Have one answer array in a pass, store the product of all elements to left and in next pass multiply it with product of all elements to right of it, vola that's your answer.

```
public int[] productExceptSelf(int[] nums) {
        int [] ans=new int[nums.length];
        ans[0]=1;
        for(int i=1;i<nums.length;i++){
            ans[i]=ans[i-1]*nums[i-1];
        }
        int rp=1;
        for(int i=nums.length-2;i>-1;i--){
	        rp*=nums[i+1];
            ans[i]=ans[i]*rp;
        }
        return ans;
    }
```

Time - O(n)
Space - O(n)