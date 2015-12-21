# Lit reference

## User Guide

- [How to use variables](https://github.com/maekawatoshiki/lit-x86/wiki/lit_variables)
- [How to use 'require'](https://github.com/maekawatoshiki/lit-x86/wiki/lit_require)

## The variables

- The type has int, char, string.
- Can use local var. and global var.

```rb
# local vars declare
i = 10 # i is variable of int
str:string = "hello" # str is var. of string
ch:char = 'A' # ch is var. of char
```
- must declare gloval vars source code's first! and starts from $

- global vars cannot assignment other than constant when **first declare**

```rb
# gloval vars declare
$Global = 10 # Global is global var. Global has 10 of int
$Hello:string = "Hello"
# $var = func() <<< DO NOT
local_var = func()
# $late = 100 <<< DO NOT
```

## puts & output & printf

### puts

The puts can output int and string to stdout, and append \n
But, cannot output content of string var.

```rb
puts "Hello" # => Hello\n
puts "Num = ", 10 + 20 # => Num = 30\n
str:string = "hello"
puts str # => 76762064\n (?) 
# ^^^^ can run. but output the string's address
# if you want to output content of str, look at printf()
```

### output

Same puts but don't output the \n

```rb
output "Hello" # => Hello
output "N = ", 1+2 # => N = 3
```

### printf

- The usage is such as printf of C.

```rb
sum = 1 + 2
str:string = "Hello world!"
# don't use "puts str", use as follows vv 
printf "%s\n", str # => Hello world!\n
printf "Hello world!\n" # => Hello world!\n
printf "%d + %d = %d", 1, 2, sum # => 1 + 2 = 3
printf "%c\n", 'A' # => A\n
```

## Expression
- Lit can only use integer calculation.
- On Lit, 0 is false, others are true.
```rb
1 + 2 # => 3
2 + 2 * 3 => 8
(2 + 2) * 3 # => 12
1 / 2 # => 0 (not 0.5)
# logic 
1 and 1 # => 1 
1 & 1 # same
1 or 0 # => 1
1 | 0 # same
1 xor 0 # => 1
1 ^ 0 # same
1 + 2 < 3 # => 0
1 + 2 <= 3 # => 1
i = 0
i++ # => 0, but content of i is 1
i-- # => 1, but content of i is 0
1 + 2 # true
1 - 1 # false
```

### Array 
- Lit can use arrays.
examples:

```rb
a = Array(10)
a[0] = a[1] = 100
puts a[0] + a[1] # => 200\n
str:string = Array(10)
# str = "Hi" << do not
str[0] = 'H'
str[1] = 'i'
str[2] = 0
printf "%s\n", str # => Hi\n
```

## control syntax

### if

```rb
# Even? Odd?
n = rand() % 10 # => rand() generates random number
if n % 2 == 0
  puts n, " is even"
elsif n % 2 == 1 
  puts n, " is odd"
else
  puts "error??"
end
```

### for & while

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
  # return ret << OK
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

```rb
def strcpy(s:string, d:string)
  for i = 0, d[i] != 0, i++
    s[i] = d[i]
  end
end
str:string = Array(10) # Make 10 charactors strings.
strcpy(a, "Hello!")

printf "%s\n", a # => Hello!\n
```

## Module
- Lit can use module! but yet beta version..
examples:
```rb
module User
	$name:string = 0
	$old = 0
	def init 
		name = Array(32)
	end
	def set_info(uname:string, uold)
		# String.copy(uname, name) <= look at examples/includes.rb in repo
		name = uname
		old = uold
	end
	def get_old
		old
	end
	def get_name
		name
	end
end

User.init()
User.set_info("Maekawa", 20)
printf "Name: %s, %d years old\n", User.get_name(), User.get_old()
```
