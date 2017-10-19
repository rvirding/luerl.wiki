The Lua interpreter runs entirely inside its own Lua virtual machine implemented in pure the Erlang/OTP, however by itself has no access to any Erlang functions or modules.

This means that the only way to extend the reach of a lua script is by filling the tables in the interpreter state with (lua)functions that can reach over that boundary.

On the most basic level the standard libraries (`luerl_lib_...`) provide some of those functions. When `luerl:init()` is run to create a new lua-state those libraries get loaded and their functions added to the related tables, `luerl_lib_io` is loaded to `io` and so on.

That is a good start for basic programs but in the case we use luerl to extend our own program with scripting capabilities we need more. Adding our own functions (that call our own erlang logic) can be done by using `luerl:set_table/3` with a function as the second argument.

## Functions

Before we go into details how to do that a few words should be lost about how functions are handled in luerl. A lua function maps to an erlang function with two arguments:

* the list of arguments passed to the lua function
* the current state of the lua interpreter

It then does it's magic and returns a tuple of two arguments:

* a list of return values
* the new state of the lua interpreter

So the call:

```lua
add(1, 2) # => 3
```

would look like this for the erlang code interpreting it:

```erlang
add([1, 2], St) ->
  {[1 + 2], St}
```

### return values

We can return a few value types from a function (as each element of the return list):

* a number (will always be treated as a float)
* a (binary)string
* a table, which is represented as a list of tuples where the 1st argument is a key and the second is the value.
* an list (which will then be translated into a table with integer indexes)
* a function (of the arrity 2)

## Example: add function
A very trivial example would be a add function:

```erlang
%% Initiate an empty state.
St0 = luerl:init().
%% Put the add function in the main table of the state (and get a new one)
St1 = luerl:set_table([add], fun([A, B], St) -> {[A + B], St} end, St0).
%% evaluate a little example script.
luerl:eval("return add(1, 1)", St1).
```

A more complex example would be creating a process that counts things (yes that can also be done with variables but lets ignore that part). We implement a function called `counter` that will spawn a new erlang process that waits for messages. Then we return a table with 3 functions (`add`, `sub`, and `get`) that act as closures around the processes PID. We now have a lua table that can uses `send`, `receive` and `spawn` all functions that usually can't be accessed from luerl directly.

## Example: counter process

```erlang
%% Our loop function for the process
Loop = fun(N, L) ->
         receive
           {get, Pid, Ref} ->
             Pid ! {count, Ref, N},
             L(N, L);
           {add, X} ->
             L(N + X, L);
           {sub, X} ->
             L(N - X, L)
          end
        end.
%% The initial state.
St0 = luerl:init().
%% We add the counter function that returns a table
St1 = luerl:set_table([counter], fun([Initial], St) -> 
  %% Spawn a process with the loop function (defined above).
  Pid = spawn(fun() -> Loop(Initial, Loop) end),
  %% Create a table (a list of tuples) to return
  %% those anonymous functions use Pid which is defined in
  %% the current scope but won't be visible outside or to lua.
  R = [{add, fun([N], StF) -> Pid ! {add, N}, {[N], StF} end},
       {sub, fun([N], StF) -> Pid ! {sub, N}, {[N], StF} end},
       {get, fun([], StF) -> 
               Ref = erlang:make_ref(),
               Pid ! {get, self(), Ref},
               receive
                 {count, Ref, N} ->
                   {[N], StF}
               after
                 10000 ->
                   {[timeout], StF}
               end
             end}],
     %% return the table we just created
     {[R], St}
   end, St0).
%% We call a little script now it will:
%% 1) create a new counter
%% 2) print the initial state
%% 3) add 1 to the counter
%% 4) print the changed state
luerl:eval("c = counter(0); print(\"0: \", c.get()); c.add(1); print(\"1: \", c.get())", St1).
%% The output will be:
%%   1: 0
%%   2: 1
```

## Sandboxing

Sometimes we want to do exactly the opposite, not add functionality to what the luerl interpreter can do but remove it. Since, as discussed above, the only way it can access functionality is if it is stored in one of the tables (that reside in the state) restricting functionality is as simple as removing some of the tables.

If we for example we really hate math and want to make sure no mathematical functions are ever called in scripts we run we could do the following:

```erlang
St0 = luerl:init().
St1 = luerl:set_table([math], <<"no math for you!">>, St0).
luerl:eval("return math", St1).
```

Of cause this also works with other tables, like `io` or `file` which would prevent a lua script to access files or perform IO-operations (not as fun as forbidding math but in some cases still helpful).