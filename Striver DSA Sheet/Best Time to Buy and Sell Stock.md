You are given an array `prices` where `prices[i]` is the price of a given stock on the `ith` day.

You want to maximize your profit by choosing a **single day** to buy one stock and choosing a **different day in the future** to sell that stock.

### Brute Force
The very first solution that comes into my mind is brute force solution that for every day, we would calculate the maximum profit by trying every future day.

```
public int maxProfit(int[] prices) {
	int profit=0;
	for(int i=0;i<prices.length-1;i++){
		for(int j=i+1;j<prices.length;j++){
			profit=Math.max(profit,prices[j]-prices[i]);
		}
	}
	return profit;
}
```

Time - O(n^2)
Space - O(1)

### Optimal ## One-Pass
Track the profit if sold today if bought at the minimum rate in past

```
public int maxProfit(int[] prices) {
        int buy=prices[0],profit=0;
        for(int i=1;i<prices.length;i++){
            profit=Math.max(profit,prices[i]-buy);
            buy=Math.min(buy,prices[i]);
        }
        return profit;
    }
```
