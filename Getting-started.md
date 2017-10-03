### How-to install Luerl
Lua is implemented in [Luerl](https://luerl.org) as a library to start using it you first need to include the library on your Erlang project as dependency on your OTP application.

For this tutorial we're going to use [erlang.mk](https://erlang.mk) to setup quickly our environment, build our code and start or stop our release.

Erlang.mk is very easy to setup: all that you need to do is to create a folder, put Erlang.mk in it, and write a Makefile containing:

`include erlang.mk`

For a step by step:

`$ mkdir luerl_demo`

`$ cd luerl_demo`

`$ curl https://erlang.mk/erlang.mk -o erlang.mk`

`$ echo "DEPS = luerl\ninclude erlang.mk" > Makefile`

`$ make`

From that point onward you can create an src/ folder or start using erlang.mk [templates](https://erlang.mk/guide/getting_started.html#_using_templates).

### How-to hello world
`$ git clone https://github.com/nonsensews/luerl_demo.git`

`$ cd luerl_demo`

`$ curl https://erlang.mk/erlang.mk -o erlang.mk`

`$ make`

`$ ./hello.sh`

### Show me the ships!
For the impatiente

`$ cd ships`

`$ ./demo.sh`

### TBD
explain more and make things more tutorial-lish lol still in progress.