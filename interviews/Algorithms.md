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

## Suppose you have a stream. Only integers show up from that stream. This stream is super duper long. You know there is a number appearing more than N/2, with N the size of that stream. Provide an algorithm that returns what this number is.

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

## Given is an integer array, including both positive and negative numbers. Return the sub-array with the greatest sum.

To test your algorithm:

```
algo([20, -50, 40]) = [40]
algo([3, -20, 40, -30, 15, 17]) = [40, -30, 15, 17]
algo([22, -2, 3, -20, 40, -30, 15, 17]) = [22, -2, 3, -20, 40, -30, 15, 17]
```

The algorithm below proceeds as following: we collect all the sub-arrays having only positive integers. Then, we try to join them to see if, despite of negative integer sub-arrays, the sum is greater than before. 

To avoid browsing the array several times, the algo relies on a graph and updates it step by step, in order to return instantly the expected sub-array. 

```ruby
# Trims negative elements (before/after)
def trim_negative(a)
  has_trimmed_start = false
  outcome = []
  # A recursive anonymous function would be a better solution
  # but Ruby does not support them
  tmp = []  

  a.each do |e|
    if has_trimmed_start
      if e >= 0
        tmp.each { |x| outcome << x }
        tmp = []
        outcome << e
      else
        tmp << e
      end
    else
      if e >= 0
        has_trimmed_start = true
        outcome << e
      end
    end
  end

  outcome 
end  

# This algorithm needs a couple of structures
class Vertex
  attr_accessor :start_index
  attr_accessor :end_index
  attr_accessor :value

  def initialize(start_index = 0)
    @start_index = start_index
    @value = 0
  end
end

class Edge
  attr_accessor :source
  attr_accessor :dest
  attr_accessor :value

  def initialize(source, dest, value)
    @source = source
    @dest = dest
    @value = value
  end
end

class Graph
  def initialize
    @vertices = []
    @edges = []
  end

  def each_vertex(&f)
    @vertices.each { |v| f.call(v) }
  end

  def add_vertex(v)
    @vertices << v
  end

  def add_edge(e)
    @edges << e
  end
end

# This algorithm does not support an array full of negative integers.
# However, further to the wordings above, we assume there is at least
# a single integer.
def greatest_sum(source)
  max_edge = 0
  start_index = 0 # Start index of the longest sub-array
  end_index = 0
  # dist is similar to the one from Djikstra's algorithm
  # It denotes the distance from any vertex to the latest visited one
  dist = {}
  a = trim_negative source
  first_positive = true
  first_negative = true
  current_vertex = nil
  current_transition = 0
  graph = Graph.new

  # Connects current vertex to all the other ones
  add_new_edges = Proc.new do
    graph.each_vertex do |v|
      edge = nil
      if v == current_vertex
        edge = Edge.new v, v, v.value
      else
        value = dist[v] + current_transition + current_vertex.value
        edge = Edge.new v, current_vertex, value
        dist[v] = value # Update current distance
      end

      graph.add_edge edge

      if max_edge < edge.value
        max_edge = edge.value
        start_index = v.start_index
        end_index = current_vertex.end_index
      end
    end
  end

  a.each_with_index do |e, i|
    if e >= 0
      if first_positive
        # Starting a new positive integer sub-array
        first_positive = false
        first_negative = true
        current_vertex = Vertex.new i
        dist[current_vertex] = 0
        graph.add_vertex current_vertex
      end

      current_vertex.value += e
    else
      if first_negative
        # Starting a new negative integer sub-array
        first_positive = true
        first_negative = false
        current_vertex.end_index = i - 1
        dist[current_vertex] = current_vertex.value
        # All the details about the current vertex have been collected
        # Hence, update the graph
        add_new_edges.call()
        current_transition = 0
      end

      current_transition += e
    end
  end

  current_vertex.end_index = a.length - 1
  add_new_edges.call() # Do not forget last call

  a.slice start_index, (end_index - start_index + 1)
end
```

## How do you store an integer tree into a string? Provide the parsing algorithm as well. Any node has n children.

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

## Writing a random number generator

* [https://en.wikipedia.org/wiki/Random_number_generation#Computational_methods](https://en.wikipedia.org/wiki/Random_number_generation#Computational_methods)
* [https://en.wikipedia.org/wiki/Pseudorandom_number_generator](https://en.wikipedia.org/wiki/Pseudorandom_number_generator)

## Merging sorted arrays

You have two sorted arrays. Merge into a single sorted array. Once done, the final array should not contain any duplicate.

```ruby
def merge_arrays(a, b)
  outcome = []
  i = 0
  j = 0
  s1 = a.length
  s2 = b.length
  last = nil

  while i < s1 && j < s2
    e = a[i]
    f = b[j]

    if e < f
      if e != last
        outcome << e
        last = e
      end

      i += 1
    else
      if f != last
        outcome << f
        last = f
      end

      j += 1
    end
  end

  while i < s1
    e = a[i]
    if e != last
      outcome << e
      last = e
    end
    i += 1
  end

  while j < s2
    f = b[j]
    if f != last
      outcome << f
      last = f
    end
    j += 1
  end

  outcome
end
```

## User friendly numbers

Write a function that returns a user friendly version of any integer. For example, using `123,456` as an input returns `one hundred twenty three thousands four hundreds fifty six`.

```ruby
$numbers = ["one", "two", "three", "four", "five", "six", "seven", "height", "nine"]
$tenth = ["twenty", "thirty", "forty", "fifty", "sixty", "seventy", "eighty", "ninety"]
$specials = ["ten", "eleven", "twelve", "thirteen", "fourteen", "fifteen", "sixteen", "seventeen", "eighteen", "nineteen"]


def get_power(i)
  return "billions" if i > 9
  return "millions" if i > 6
  return "thousands" if i > 3
  return ""
end

def get_number(e)
  $numbers[e - 1]
end

def get_tenth(e)
  $tenth[e - 2] + " "
end

def get_special_tenth(e)
  $specials[e] + " "
end

def build_packet(buff)
  (buff.length...3).to_a.each { |e| buff.unshift 0 }
  outcome = ""
  special_tenth = false

  if buff[0] != 0
    outcome += "#{get_number(buff[0])} hundreds "
  end
  if buff[1] != 0
    if buff[1] == 1
      outcome += get_special_tenth(buff[2])
      special_tenth = true
    else
      outcome += get_tenth(buff[1])
    end
  end
  if buff[2] != 0 && !special_tenth
    outcome += get_number(buff[2]) + " "
  end

  outcome
end

def user_friendly_number(n)
  v = n
  buff = []
  i = 0
  outcome = ""

  while v > 0
    e = v % 10
    buff.unshift e
    i += 1
    if i % 3 == 0
      outcome = build_packet(buff) + get_power(i) + " " + outcome
      buff = []
    end
    v = (v - e) / 10
  end

  if i % 3 != 0
    outcome = build_packet(buff) + get_power(i) + " " + outcome
  end

  return outcome
end

puts "123 - " + user_friendly_number(123)
puts "123456 - " + user_friendly_number(123456)
puts "12345 - " + user_friendly_number(12345)
```

## Generating plate number combinations

A Californian plate number has 7 characters which are from the same set including any letter and any number. Write a function which generates any combination.

```ruby
def build_string(set, cursor_list)
  cursor_list.reduce("") { |s, e| s + set[e] }
end

def increment_cursor_list(list, max)
  def aux(list, max, i)
    if i < 0
      return true
    else
      e = list[i]
      if e + 1 == max
        list[i] = 0
        return aux(list, max, i - 1)
      else
        list[i] = e + 1
        return false
      end
    end
  end

  aux(list, max, list.length - 1)
end

def generate_combinations(set, length)
  cursor_list = (0...length).to_a.reduce([]) { |acc, e| acc + [0] }
  s = set.length
  outcome = ""

  while true
      outcome += build_string(set, cursor_list) + ";"
      return outcome if increment_cursor_list(cursor_list, s)
  end
end
```
