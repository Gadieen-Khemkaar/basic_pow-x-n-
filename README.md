
# LeetCode 50 – Pow(x, n)

## Problem
Implement the function `myPow(x, n)` to calculate **x raised to the power n** (`x^n`), handling both positive and negative integers for `n`.  
Must run efficiently even for very large `|n|` (up to 2^31 - 1).

---

## Approach – Binary Exponentiation (Fast Power)

### Why not a simple loop?
A naive approach multiplies or divides `x` exactly `|n|` times, which is **O(|n|)**.  
For `n = 1,000,000,000`, that means a billion operations — far too slow.

### Optimization Insight
We can reduce the number of multiplications using the property:
- If `n` is **even**:  
  \[
  x^n = (x^2)^{n/2}
  \]
- If `n` is **odd**:  
  \[
  x^n = x \cdot (x^2)^{(n-1)/2}
  \]

This way, the exponent size halves each time → **O(log |n|)** complexity.

---

## Handling Negative Exponents
If `n` is negative:
1. Convert the exponent to positive: `exp = -n` (stored in `long long` to avoid overflow when `n == INT_MIN`).
2. Invert the base: `x = 1 / x`.

---

## Algorithm Steps
1. Convert `n` to `long long` → `exp` to safely handle `INT_MIN`.
2. If `exp < 0`, invert `x` and make `exp` positive.
3. Initialize `result = 1`.
4. While `exp > 0`:
   - If `exp` is odd → multiply `result` by `x`.
   - Square `x`.
   - Divide `exp` by 2.
5. Return `result`.

---

## Code
```cpp
class Solution {
public:
    double myPow(double x, int n) {
        long long exp = n; // avoid overflow for INT_MIN
        if (exp < 0) { 
            x = 1 / x;
            exp = -exp;
        }

        double result = 1;
        while (exp > 0) {
            if (exp % 2 == 1) { // if exponent is odd
                result *= x;
            }
            x *= x;     // square the base
            exp /= 2;   // halve the exponent
        }
        return result;
    }
};
````

---

## Example Runs

```
Input: x = 2.00000, n = 10
Output: 1024.00000

Input: x = 2.10000, n = 3
Output: 9.26100

Input: x = 2.00000, n = -2
Output: 0.25000
```

---

## Complexity Analysis

* **Time Complexity**: O(log |n|)
* **Space Complexity**: O(1)

