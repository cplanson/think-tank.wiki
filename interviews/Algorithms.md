## Fibonacci

I-don't-give-a-shit-about-the-job form:

```ruby 
def fibo(n)
  return 0 if n == 0
  return 1 if n == 1
  return fibo(n - 1) + fibo(n - 2)
end
```

Iterative form:

```ruby
def fibo(n)
  return 0 if n == 0
  return 1 if n == 1
  a = 0
  b = 1
  (2..n).to_a.each do |i|
    tmp = a
    a = b
    b = tmp + b
  end
  
  b
end
```

Functional way:

```ruby
def fibo_aux(i, n, a, b)
  if i == n
    a + b
  else
    fibo_aux(i + 1, n, b, a + b)
  end
end

def fibo(n)
  return 0 if n == 0
  return 1 if n == 1
  return fibo_aux(2, n, 0, 1)
end
```

## Pow function

```ruby
def pow(x, y)
  return 1 if y == 0
  return x if y == 1 # Optional
  a = pow x, y / 2 # Assuming it is an integer division
  if y.odd?
    x * a * a
  else
    a * a
  end  
end
```

## Suppose you have a stream. Only integers show up from that stream. This stream is duper long. You know there is a number appearing more than N/2, with N the size of that stream. Provide an algorithm that returns what this number is.

We also assume the following:

* You can manipulate a `Stream` object. It offers two methods `getNext()` and `hasNext()`.

```ruby
def get_number(stream)
  current_number = -1 # Potential number we are looking for 
  current_sub_length = 0 # Number of appearances in the substring
  current_length = 0 # Inspected substring's length
  
  while stream.has_next()
    n = stream.get_next()
    
    if n == current_number || current_number == -1
      current_sub_length += 1
    elsif current_sub_length < current_length / 2
      # Number showed up less than current_length / 2
      # Simply toss it out and reset the substring
      current_sub_length = 0
      current_length = 0
      current_number = n
    end 
    
    current_length += 1  
  end
  
  current_number
end
```

Here is the trick: if a number does not show up `tmp_length/2` in the current substring, it is not a candidate anymore. 

## You have an integer array. It includes both positive and negative numbers. Return the sub-array with the greatest sum.

**TODO: the algo below does not work. I have a solution I will write asap.**

```ruby
def biggest_sum(a) 
    max = 0
    outcome = []
    sum = 0
    tmp = []
    
    a.each |e|
      if e < 0
        if max < sum
          max = sum
          outcome = tmp
        end
        tmp = []
        sum = 0
      else
        sum += e
        tmp << e
      end
    end
    
    outcome
end
```

## How do you store an integer tree into a string? Provide the parsing algorithm as well. Any node in this tree has n children.

JSON or XML are viable answers. However, you can streamline the outcome.

![Tree structure](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f7/Binary_tree.svg/192px-Binary_tree.svg.png)

A representation of this tree would be:

```
2;7;2>6;5>11>>>5;9;4
```

`;` is a delimiter ; `>` denotes we are moving back into the tree view.

```ruby
def parse_tree(string)
  buffer = nil
  current_node = nil
  tree = Tree.new
  
  string.each_char |c|
    if c == ';'
      n = Node.new buffer.to_i
      
      if current_node.nil?
        tree.root = n
      else
        current_node.addChild n
      end
      
      current_node = n
      buffer = nil
    elsif c == '>'
      current_node = current_node.parent
    else
      buffer = "" if buffer.nil?
      buffer += c
    end  
  end
  
  tree
end
```

## Given is an array containing N numbers, A[0], A[1], ... A[N-1]. Compute the  array B of length N, such that B[i] = A[0]\*A[1]\*...A[i-1]\*A[i+1]...\*A[N-1]. Algorithm should work in time  O(N), memory O(N) and can't use division.

Solution using functional/lazy programming. Generating the array is O(n)/O(n) but the first access to any element is O(n) as well.

```ruby
def my_algo(a)
  b = []
  a.each_with_index do |e, i|
    b << lazy_computation a, i
  end
  
  b
end

def lazy_computation(a, i)
  def lazy_computation_aux(a, i, j, n)
    return 1 if j == n
    return lazy_computation(a, i, j + 1, n) if j == i
    a[i] * lazy_computation(a, i, j + 1, n)
  end
  
  lambda { return lazy_computation(a, i, 0, a.length) }
end
```

## Given is an array containing N numbers, which are either 1, 0 or -1. Find out the length of the longest contiguous subsequence going from index i to j, such that A[i]+A[i+1]..+A[j-1]+A[j] == 0.

You should have:

```
algo([0, 1, -1, -1, 1, 1]) = 5
algo([0, 1, -1, -1, 1, 1, 0]) = 5
algo([1, 1, 1, 1]) = 0
algo([0, -1, -1, 1, -1, 1]) = 4
algo([-1, 0, -1]) = 1
```
The algorithm below reduces the size of the sub-array step by step until the sum is 0. Then, it captures any nearby zero, in order to get the greatest length.

```ruby
def find_longest_sequence(a)  
  sum = a.inject(:+)
  i = 0
  j = a.length - 1
  
  while sum != 0
    return 0 if i > j
      
    x = a[i]
    if x == 0 || (x > 0 && sum > 0) || (x < 0 && sum < 0)
      i += 1
      sum -= x
      break if sum == 0
    end
    
    y = a[j]
    if y == 0 || (y > 0 && sum > 0) || (y < 0 && sum < 0)
      j -= 1
      sum -= y
    end
  end
  
  # Capture as many zeros as possible to extend the length
  while i > 0 && a[i - 1] == 0
    i -= 1
  end
  
  while j < (a.length - 1) && a[j + 1] == 0
    j += 1
  end
  
  j - i + 1
end
```
