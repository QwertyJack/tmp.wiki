```python
#!/usr/bin/env python
#
# How many permutations of the 26 letters are there that contains
# neither of the sequences MATH nor FUN?
#
# The answer is: `n! - (n - 3)! - (n - 2)! + (n - 5)!`.
# To prove that, let `n = 8` and calculate whether the answer is `39486`.
#

from itertools import permutations


def brute_force(X):
  ans = 0
  for arrangement in permutations(X):
    arr = ''.join(arrangement)
    if not 'MATH' in arr and not 'FUN' in arr:
      ans += 1
  return ans


def our_theorem(X):
  def factorial(n):
    """ Calculate `n!`"""
    if n == 0 or n == 1:
      return 1
    else:
      return (n*factorial(n-1))

  n = len(X)
  return factorial(n) - factorial(n - 3) - factorial(n - 2) + factorial(n - 5)


if __name__ == '__main__':
  X = 'MATHFUN!'  # suppose we only have 8-letters
  assert brute_force(X) == our_theorem(X), 'our theorem is wrong!'

```