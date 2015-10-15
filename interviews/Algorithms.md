## Fibonacci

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
