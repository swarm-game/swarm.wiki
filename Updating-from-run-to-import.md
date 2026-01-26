Through version 0.8, Swarm had a `run` command which could be used to execute an external `.sw` file.  However, this command was naive and broken in many ways.  As of version 0.9, Swarm has a proper `import` construct which can be used to import definitions from another file.

The syntax of the new `import` construct is
```
import "foo.sw" in e
```
where `e` is any expression.  Alternatively, one can use a semicolon in place of `in`, i.e. `import "foo"; e`.  Any definitions found in `"foo.sw"` will be in scope in `e`.  For example, if `foo.sw` contains
```
def x : Int = 3 end
def y : Int = x + 1 end
```
then `import "foo.sw" in x + y` will evaluate to `7`.

* If the argument to `import` does not end in `.sw`, Swarm will try automatically adding `.sw` if the version without the extension does not exist.  So you can alternatively write `import "foo"` instead of `import "foo.sw"`.
* If the argument to `import` starts with a slash, or a drive letter, it will be interpreted as an absolute path.
* If the argument to `import` starts with a `~`, it will be located in the home directory.
* Otherwise, the path will be interpreted relative to the location of the file containing the `import` (or the current working directory, if the `import` was typed at the REPL).

If you used to have something like `foo.sw`:
```
def go = ... end

go
```
and `run "foo.sw"` in another file, try removing the call to `go` in `foo.sw`, and writing `import "foo"; go`.