[Luerl](https://luerl.org) implement standard [Lua](https://lua.org) 5.2 in pure Erlang to start using the project you need to include the luerl library as new dependency on your OTP application.

#### Hex
You can install `luerl` from [hex.pm](https://hex.pm/packages/chumak) by including the following in your `rebar.config`:

```
{deps,[
	{luerl, "X.Y.Z"}
]}.
```
where _X.Y.Z_ is one of the [release versions](https://github.com/rvirding/luerl/releases).

For more info on rebar3 dependencies see the [rebar3 docs](http://www.rebar3.org/docs/dependencies).

#### Erlang.mk
Or use [erlang.mk](https://erlang.mk) to setup quickly your environment, build the code and project release.

Create a Makefile and include luerl to the project dependencies.

``` Makefile
DEPS = luerl
```

#### Source code
`$ git clone https://github.com/rvirding/luerl.git`