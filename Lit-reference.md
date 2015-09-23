# Lit reference

## The variables

Variable doesn't need declare.

```rb
$GLOBAL = 10 # global variable!! (need $)
array = Array(10) # Array(N) makes array with N elements
array[0] = 12345
i = GLOBAL # don't use $
i = i + 10
i++ # Can use inc
i--
# i == 20
```

## puts & output & printf

- puts

The numbers or strings and \n output to stdout

```rb
puts "Hello" # => Hello\n
puts "Num = ", 10 + 20 # => Num = 30\n
```

- output

The numbers or strings output to stdout only

```rb
output "Hello" # => Hello
output "N = ", 1+2 # => N = 3
```

- printf

Usage is as printf.

```rb
sum = 1 + 2
printf "Hello world!\n" # => Hello world!\n
printf "%d + %d = %d", 1, 2, sum # => 1 + 2 = 3
printf "%c\n", 'A' # => A\n
```

## control syntax

- if

```rb
# Even? Odd?
n = rand() % 10 # => rand() generates random number
if n % 2 == 0
  puts n, " is even"
elsif n % 2 == 1
  puts n, " is odd"
else
  puts "??"
end
```

- for & while

```rb
for i = 0, i < 10, i++
  puts "i = ", i
end

i = 65
while i <= 90
  printf "ASCII = %c\n", i
  i++
end
```

## Function

- def ---function_name---

```rb
def sum(a, max)
  ret = 0
  for min = a, min <= max, min++ 
    ret = ret + min
  end
  ret # not need return
end

puts sum(0, 10) # => 55\n
```

```rb
$NUMBER = 0
$FIZZ = 1
$BUZZ = 2
$FIZZBUZZ = 3

def fizzbuzz(i)
  if i % 15 == 0
    return FIZZBUZZ
  elsif i % 5 == 0
    return BUZZ
  elsif i % 3 == 0
    return FIZZ
  else
    return NUMBER
  end
end

puts fizzbuzz(15) # => 3\n (fizzbuzz)
```

## Strings

```
def strcpy(s:string, d:string)
  for i = 0, d[i] != 0, i++
    s[i] = d[i]
  end
end
str:string = Array(10) # Make 10 charactors strings.
strcpy(a, "Hello!")

printf "%s\n", a # => Hello!\n
```

