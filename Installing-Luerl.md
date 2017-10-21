[Lua](https://lua.org) is implemented in [Luerl](https://luerl.org) as a library to start using it you need to include luerl as dependency on your OTP application.

#### Hex
If your project use [rebar3](http://www.rebar3.org/) and [hex.pm](http://hex.pm), you can specify dependencies in your rebar.config like `{deps, [luerl]}`.

#### erlang.mk
Or use [erlang.mk](https://erlang.mk) to setup quickly your environment, build the code and project release.

Erlang.mk is very easy to setup: create a folder, put Erlang.mk in it, and write a Makefile with the next code snippet, there you can make the correct changes to reflect your project needs.

``` Makefile
PROJECT = ophelia
DEPS = luerl
include erlang.mk
```

`$ make`