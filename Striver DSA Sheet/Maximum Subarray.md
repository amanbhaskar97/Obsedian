Parse through the array having a sum recorded, reset it to zero in case of negative and check the maximum sum.
ans would be maximum sum noted.
In case of all negative integers, just return the least negative integer.

### Mine

```
public int maxSubArray(int[] nums) {
        int sum=0;
        int ans=Integer.MIN_VALUE;
        int max=Integer.MIN_VALUE;
        for(int i=0;i<nums.length;i++){
            max=Math.max(max,nums[i]);
            sum+=nums[i];
            if(sum<0) sum=0;
            else ans=Math.max(ans,sum);
        }
        ans=Math.max(ans,max);
        return ans;
    }
```

Time - O(n)
Space - O(1)

### Optimal
```
public int maxSubArray(int[] nums) {
        int sum=nums[0];
        int ans=nums[0];
        for(int i=1;i<nums.length;i++){
            sum=Math.max(sum+nums[i],nums[i]);
            ans=Math.max(ans,sum);
        }
        return ans;
    }
```

Time - O(n)
Space - O(1)