# Python Practice Problems with Solutions

## Day 1-2: Fundamentals (5 Problems)

### Problem 1: Two Sum
**Question**: Given an array of integers and a target sum, return indices of two numbers that add up to the target.

```python
def two_sum(nums, target):
    """
    Time Complexity: O(n)
    Space Complexity: O(n)
    """
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []

# Test cases
assert two_sum([2, 7, 11, 15], 9) == [0, 1]
assert two_sum([3, 2, 4], 6) == [1, 2]
```

**Explanation**: Use hash map to store seen numbers and their indices. For each number, check if its complement exists.

### Problem 2: Valid Parentheses
**Question**: Check if string has valid parentheses matching.

```python
def is_valid_parentheses(s):
    """
    Time Complexity: O(n)
    Space Complexity: O(n)
    """
    stack = []
    mapping = {')': '(', '}': '{', ']': '['}
    
    for char in s:
        if char in mapping:
            if not stack or stack.pop() != mapping[char]:
                return False
        else:
            stack.append(char)
    
    return len(stack) == 0

# Test cases
assert is_valid_parentheses("()[]{}") == True
assert is_valid_parentheses("([)]") == False
```

### Problem 3: Merge Two Sorted Lists
**Question**: Merge two sorted linked lists.

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def merge_two_lists(l1, l2):
    """
    Time Complexity: O(m + n)
    Space Complexity: O(1)
    """
    dummy = ListNode(0)
    current = dummy
    
    while l1 and l2:
        if l1.val <= l2.val:
            current.next = l1
            l1 = l1.next
        else:
            current.next = l2
            l2 = l2.next
        current = current.next
    
    current.next = l1 or l2
    return dummy.next
```

### Problem 4: Remove Duplicates
**Question**: Remove duplicates from sorted array in-place.

```python
def remove_duplicates(nums):
    """
    Time Complexity: O(n)
    Space Complexity: O(1)
    """
    if not nums:
        return 0
    
    write_index = 1
    for i in range(1, len(nums)):
        if nums[i] != nums[i-1]:
            nums[write_index] = nums[i]
            write_index += 1
    
    return write_index

# Test case
nums = [1, 1, 2, 2, 3]
length = remove_duplicates(nums)
assert nums[:length] == [1, 2, 3]
```

### Problem 5: FizzBuzz
**Question**: Print numbers 1-n, replace multiples of 3 with "Fizz", 5 with "Buzz", both with "FizzBuzz".

```python
def fizz_buzz(n):
    """
    Time Complexity: O(n)
    Space Complexity: O(1)
    """
    result = []
    for i in range(1, n + 1):
        if i % 15 == 0:
            result.append("FizzBuzz")
        elif i % 3 == 0:
            result.append("Fizz")
        elif i % 5 == 0:
            result.append("Buzz")
        else:
            result.append(str(i))
    return result

# Test case
assert fizz_buzz(15)[-3:] == ["13", "14", "FizzBuzz"]
```

## Day 3-4: OOP Design (5 Problems)

### Problem 1: Stack with Min Operation
**Question**: Design a stack that supports push, pop, top, and retrieving minimum element in O(1).

```python
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = []
    
    def push(self, val):
        self.stack.append(val)
        if not self.min_stack or val <= self.min_stack[-1]:
            self.min_stack.append(val)
    
    def pop(self):
        if self.stack:
            val = self.stack.pop()
            if val == self.min_stack[-1]:
                self.min_stack.pop()
            return val
    
    def top(self):
        return self.stack[-1] if self.stack else None
    
    def get_min(self):
        return self.min_stack[-1] if self.min_stack else None

# Test
stack = MinStack()
stack.push(-2)
stack.push(0)
stack.push(-3)
assert stack.get_min() == -3
```

### Problem 2: LRU Cache
**Question**: Design Least Recently Used cache with get and put operations.

```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.cache = OrderedDict()
    
    def get(self, key):
        if key in self.cache:
            # Move to end (most recently used)
            self.cache.move_to_end(key)
            return self.cache[key]
        return -1
    
    def put(self, key, value):
        if key in self.cache:
            self.cache.move_to_end(key)
        elif len(self.cache) >= self.capacity:
            # Remove least recently used
            self.cache.popitem(last=False)
        
        self.cache[key] = value

# Test
cache = LRUCache(2)
cache.put(1, 1)
cache.put(2, 2)
assert cache.get(1) == 1
cache.put(3, 3)  # evicts key 2
assert cache.get(2) == -1
```

### Problem 3: Observer Pattern
**Question**: Implement publisher-subscriber pattern.

```python
class Subject:
    def __init__(self):
        self._observers = []
        self._state = None
    
    def attach(self, observer):
        self._observers.append(observer)
    
    def detach(self, observer):
        self._observers.remove(observer)
    
    def notify(self):
        for observer in self._observers:
            observer.update(self._state)
    
    def set_state(self, state):
        self._state = state
        self.notify()

class Observer:
    def __init__(self, name):
        self.name = name
    
    def update(self, state):
        print(f"{self.name} received update: {state}")

# Test
subject = Subject()
observer1 = Observer("Observer1")
subject.attach(observer1)
subject.set_state("New State")
```

### Problem 4: Singleton Pattern
**Question**: Create thread-safe singleton class.

```python
import threading

class Singleton:
    _instance = None
    _lock = threading.Lock()
    
    def __new__(cls):
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:
                    cls._instance = super().__new__(cls)
        return cls._instance
    
    def __init__(self):
        if not hasattr(self, 'initialized'):
            self.initialized = True
            self.data = {}

# Test
s1 = Singleton()
s2 = Singleton()
assert s1 is s2
```

### Problem 5: Factory Pattern
**Question**: Design object creation factory.

```python
from abc import ABC, abstractmethod

class DataProcessor(ABC):
    @abstractmethod
    def process(self, data):
        pass

class CSVProcessor(DataProcessor):
    def process(self, data):
        return f"Processing CSV: {data}"

class JSONProcessor(DataProcessor):
    def process(self, data):
        return f"Processing JSON: {data}"

class ProcessorFactory:
    @staticmethod
    def create_processor(file_type):
        processors = {
            'csv': CSVProcessor,
            'json': JSONProcessor
        }
        
        processor_class = processors.get(file_type.lower())
        if processor_class:
            return processor_class()
        raise ValueError(f"Unknown file type: {file_type}")

# Test
factory = ProcessorFactory()
csv_processor = factory.create_processor('csv')
assert "CSV" in csv_processor.process("test.csv")
```

## Key Learning Points

### Python Best Practices
1. **Use list comprehensions** for simple transformations
2. **Leverage generators** for memory efficiency
3. **Use context managers** for resource management
4. **Apply SOLID principles** in OOP design
5. **Handle exceptions** gracefully

### Common Patterns
1. **Two-pointer technique** for array problems
2. **Hash maps** for O(1) lookups
3. **Stack/Queue** for parsing and BFS/DFS
4. **Dynamic programming** for optimization
5. **Design patterns** for scalable code

### Interview Tips
1. **Clarify requirements** before coding
2. **Think out loud** during problem solving
3. **Start with brute force**, then optimize
4. **Test with edge cases**
5. **Analyze time/space complexity**
