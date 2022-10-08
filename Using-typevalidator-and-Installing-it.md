# How to use typevalidator?
## First, install the lib with:
## `pip install typevalidator`

## Using it
```
aninteger = 42

anstring = "Hello, there!"
```
Here, we defined two variables, `aninteger` with the Value of `42` and `anstring` with the value `Hello, there`.

So the `aninteger` is a `Integer (int)` and `anstring` is a `String (str)`.

lets try it!
Our code:
```
from typevalidator import isint
aninteger = 42
anstring = "Hello, there!"

if isint(aninteger) == True:
    # It is an integer
    print("Is an Integer")
else:
    # It isn`t an Integer
    print("this is no Integer! :( ")
```

The output will be:
`Is an Integer`

If we run this code:
```
from typevalidator import isint
aninteger = 42
anstring = "Hello, there!"

if isint(anstring) == True:
    # It is an integer
    print("Is an Integer")
else:
    # It isn`t an Integer
    print("this is no Integer! :( ")
```

The output will be:
`this is no Integer! :( `

See, it`s easy!
You can do the same with:
`ifint()` Integer 42
`iffloat()` Float 4.2
`ifstring()` String "Hello World!"
`iflist()` List (´["42", "type", "validator"]
`ifdict()` Dictonary ("Key": 42)
`ifbool()` Boolean (True False None)
`iftuple()` Tuple ("Key": 42, 42)