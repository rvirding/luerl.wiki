[Luerl](https://luerl.org) implement standard [Lua](https://lua.org) 5.2 in pure Erlang to start using the project you need to include the luerl library as new dependency on your OTP application.

#### Hex
If your project use [rebar3](http://www.rebar3.org/) and [hex.pm](http://hex.pm), you can specify dependencies in your rebar.config like `{deps, [luerl]}`.

#### Erlang.mk
Or use [erlang.mk](https://erlang.mk) to setup quickly your environment, build the code and project release.

Create a Makefile and include luerl to the project dependencies.

``` Makefile
DEPS = luerl
```

#### Source code
`$ git clone https://github.com/rvirding/luerl.git`