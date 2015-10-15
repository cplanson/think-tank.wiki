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
  
  while stream.hasNext()
    n = stream.getNext()
    
    if n == current_number || current_number == -1
      current_sub_length += 1
    else if current_sub_length < current_length / 2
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
