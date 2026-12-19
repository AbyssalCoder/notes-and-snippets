## 2026-06-08

Practiced Docker Containers with some exercises.

The hands-on practice made the theory click.


<!-- formatting -->

## Fibonacci Sequence

### Iterative approach

```python
def fibonacci(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a

for i in range(10):
    print(fibonacci(i), end=' ')
# 0 1 1 2 3 5 8 13 21 34
```

**Key takeaway:** The iterative version runs in O(n) time and O(1) space.


<!-- indent fix -->

## 2026-06-14

Morning study session: Lovable.

Going to revisit this topic next week for deeper understanding.

## Exception Handling

```python
def safe_divide(a, b):
    try:
        return a / b
    except ZeroDivisionError:
        print('Cannot divide by zero!')
        return None
    except TypeError as e:
        print(f'Type error: {e}')
        return None
    finally:
        print('Division attempted.')

print(safe_divide(10, 3))
print(safe_divide(10, 0))
```

`finally` always runs — useful for cleanup.

## 2026-07-06

Explored Array Traversal — here are my notes.

Understanding the 'why' behind this made everything clearer.

## Linear Search

```python
def linear_search(arr, target):
    for i, val in enumerate(arr):
        if val == target:
            return i
    return -1

nums = [4, 2, 7, 1, 9]
print(linear_search(nums, 7))  # 2
print(linear_search(nums, 5))  # -1
```

Time complexity: O(n). Works on unsorted arrays.

## Number Pyramid Pattern

```python
n = 5
for i in range(1, n + 1):
    print(' ' * (n - i) + ' '.join(str(j) for j in range(1, i + 1)))
```

Output:
```
    1
   1 2
  1 2 3
 1 2 3 4
1 2 3 4 5
```

## Inheritance Example

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        raise NotImplementedError

class Dog(Animal):
    def speak(self):
        return f'{self.name} says Woof!'

class Cat(Animal):
    def speak(self):
        return f'{self.name} says Meow!'

for a in [Dog('Rex'), Cat('Whiskers')]:
    print(a.speak())
```

## Palindrome — Two-pointer Approach

```python
def is_palindrome(s):
    left, right = 0, len(s) - 1
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    return True
```

Runs in O(n/2) comparisons with O(1) extra space.

## 2026-09-27

Explored Docker Containers — here are my notes.

Need to practice this more — the edge cases tripped me up.


<!-- formatting -->


<!-- indent fix -->

## 2026-10-11

Continued learning about Git Basics.

Understanding the 'why' behind this made everything clearer.

## 2026-11-04

Morning study session: Caching.

Still need to work on the implementation details.

## Sieve of Eratosthenes

```python
def sieve(limit):
    is_prime = [True] * (limit + 1)
    is_prime[0] = is_prime[1] = False
    for i in range(2, int(limit**0.5) + 1):
        if is_prime[i]:
            for j in range(i*i, limit + 1, i):
                is_prime[j] = False
    return [i for i, v in enumerate(is_prime) if v]

print(sieve(100))
```

Efficient for generating all primes up to a limit. Runs in O(n log log n).

## 2026-12-03

Continued learning about OpenHands.

This will be useful for the upcoming project.

## 2026-12-16

Went through Python OOP Basics concepts and examples.

Still need to work on the implementation details.


<!-- fixed typo -->

## 2026-12-19

Spent some time studying Continue.dev today.

This was surprisingly intuitive once I understood the fundamentals.
