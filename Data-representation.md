Luerl represents data in two ways, the internal and external formats. The external format is designed to interface as nice as possible with native Erlang while the internal format represents data as it is handled inside the standard Lua interpreter.

In most cases using the external format is recommended as it makes code more readable and understandable. However in some cases saving the translation costs by directly manipulating data in the internal format can be worth it.

To allow this the library exports two sets of functions. To differentiate between taking the internal or external format all internal functions are **suffixed with a 1**. It is important to note that once a function for the internal representation is used there is no going back!

To illustrate the following two code examples are identical the first using the external representation the second using the internal one:

```erlang
St0 = luerl:init().
F = fun(_, StIn) ->
    {[[{<<"a">>, 1.0}]], StIn}
  end.
St1 = luerl:set_table([t], F, St0).
luerl:eval("return t()", St1).
```

```erlang
S0 = luerl:init().
F = fun ([], Sti) ->
    {T, Sto} = luerl_emul:alloc_table([{<<"a">>, 1.0}], Sti),
    {[T], Sto}
  end.
S1 = luerl:set_table1([<<"t">>], {function, F}, S0).
luerl:eval("return t()", S1). 
```

## Datatypes

For the Lua data types we internally use the corresponding Erlang:

`nil		- nil`

`true/false	- true/false`

`strings		- binaries`

`numbers		- floats`

`tables		- #table{} with array for keys 1..n, ordict for rest`

`functions	- #function{} or {function,Fun}`

See luerl.hrl for the field names of the records.

All tables are combinations of ttdicts and arrays. In each table an
array is used for integer keys >= 1 while an ttdict is used for all
other keys. We use this information when building/processing
tables. Seems like Lua internaly stores elements as a (unordered)
sequence of key-value elements, except maybe for the table part. Some
tests show that using ttdicts for all elements results the system
being 10-20% slower and using more memory.

So using the array module for positive integer keys seems a reasonable
choice. Direct read/write access is fast, but "shifting" access for
example in table.insert/remove is not that efficient. Most table
functions work after a fashion even in the "undefined" case all the
elements don't have keys only in 1..n, but it seems like the order in
which elements were added affects the outcome. We don't have any such
information available. We do try to do something reasonable that sort
of mirrors the Lua functions. 

### Nil
Nil is a type represented by the Erlang atom *nil*, whose main property is to be different from any other value. Lua uses nil as a kind of non-value, to represent the absence of a useful value.

### Booleans
Erlang atoms *true* and *false*.

### Strings
As numbers strings are represented the same in both formats, luerl uses binary strings list strings will be interpreted as a table!

### Numbers
Numbers are the same in both internal and external representations, they are represented as a simple number. Please be aware that inside the interpreter everything is treated as float as integers do not exist.

### Tables
In the external format tables are represented as lists of tuples, where the first element is the index and the second the value or as lists of values where the index is implicitly assigned by their position in the list (starting with 1). The tables `[1]` and `[{1,1}]` are identical.

In the internal format tables are represented as references, to allocate a table reference the function `luerl_emul:alloc_table/2` is that returns a new reference and a state that includes this reference then given a name using `luerl:set_table1/3`. As of writing this reading an entire table is not possible however single keys can be accessed using `luerl:get_table1/2` to resolve a name to a reference and then `luerl_emul:get_table_keys/3` to get the value for a given key in the table.

### Functions
In the **external** representations functions are simply functions of the arity two, where the first argument is a list of function arguments and the second the state at the time of function execution. They return a tuple with a list of return values as the first argument and the new state as the second. All parameters are in the **external** format and all return values need to be in the **external** format as well!

In the **internal** format functions are a tuple with the first element being the atom `function` and the second a function of the arity 2. Both the return values as well as the function parameters are in the **internal** format!