### How-to install Luerl
[Lua](https://lua.org) is implemented in [Luerl](https://luerl.org) as a library to start using it you first need to include the library on your Erlang project as dependency on your OTP application.

For this tutorial we're going to use [erlang.mk](https://erlang.mk) to setup quickly our environment, build our code and start or stop our release.

Erlang.mk is very easy to setup: create a folder, put Erlang.mk in it, and write a Makefile:

`include erlang.mk`

For a step by step:

`$ mkdir luerl_demo`

`$ cd luerl_demo`

`$ curl https://erlang.mk/erlang.mk -o erlang.mk`

http://erlang.mk/ - [User guide](http://erlang.mk/guide/)

Create a Makefile and with your favorite editor copy and paste the following snippet, making if you need the correct changes to reflect your project needs.

``` Makefile
PROJECT = ophelia
DEPS = luerl
include erlang.mk
```

`$ make`

From that point you can create an src/ folder or start using erlang.mk [templates](https://erlang.mk/guide/getting_started.html#_using_templates).

### Hello world
`$ git clone https://github.com/nonsensews/luerl_demo.git`

`$ cd luerl_demo`

`$ curl https://erlang.mk/erlang.mk -o erlang.mk`

`$ make`

`$ ./hello.sh`

### For the impatient
Show me the ships!

`$ cd ships`

`$ ./demo.sh`