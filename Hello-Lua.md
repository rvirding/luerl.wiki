To do this you need to define an interface module written in Erlang with functions you call from the standard Lua 5.2 implemented by Luerl.

There is a predefined way of building and loading such a module so it can be reached from Lua through a table like any other Lua function. 

There is also a predefined way of passing data in and out of these functions. If you look in the src directory all the modules luerl_lib_XXXX.erl are interface modules like this. If you check in the module luerl_emul.erl in the function load_lib/3 you can see how it is installed.

One reason for having it this way is that it makes sandboxing very easy as Lua code cannot do this loading, it has to be done in the surrounding Erlang.