# Variables

- You can use variables on Lit.
    - The type has int, char, string.
    - can use local and global.

```rb
# local vars declare
i = 10 # i is variable of int
str:string = "hello" # str is var. of string
ch:char = 'A' # ch is var. of char
```
- must declare gloval vars source code's first! and starts from $
- but when use var., not need $
- global vars cannot assignment other than constant when **first declare**

```rb
# gloval vars declare
$Global = 10 # Global is global var. Global has 10 of int
$Hello:string = "Hello"
puts Global # => 10
# $var = func() <<< DO NOT
local_var = func()
# $late = 100 <<< DO NOT
```

