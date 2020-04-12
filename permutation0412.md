```python
#!/usr/bin/env python
#
# How many permutations of the 26 letters are there that contains
# neither of the sequences MATH nor FUN?
#
# The answer is: `n! - (n - 4 + 1)! - (n - 3 +1)! + (n - 7 + 2)!`.
# To prove that, let `n = 8` and calculate whether the answer is `39486`.
#

from itertools import permutations

X = 'MATHFUN!'  # suppose we only have 8-letters

ans = 0
for arrangement in permutations(X):
    arr = ''.join(arrangement)
    if not 'MATH' in arr and not 'FUN' in arr:
        ans += 1
print(ans)  # should be 39486
```