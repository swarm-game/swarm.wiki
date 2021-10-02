## How can I use a `cmd bool` in an `if`?

If you try to directly use a `cmd bool` (such as `blocked`) in an `if`, it doesn't work: you'll get an error like `Can't unify bool and cmd bool`.  You have to first bind the output of the `cmd bool` to a variable, then test that, like so:
```
b <- blocked;
if b { turn back } { move }
```
If you find yourself doing this a lot, you can even make a custom version of `if` which takes a `cmd bool` instead of a `bool`:
```
def ifC : forall a. cmd bool -> cmd a -> cmd a -> cmd a 
  = \test. \then. \else.
    b <- test;
    if b then else
end
```
Now you can write
```
ifC blocked { turn back } { move }
```
  