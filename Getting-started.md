[Lua](https://lua.org) is implemented in [Luerl](https://luerl.org) as a library to start using it you need to include luerl as dependency on your OTP application.

For this tutorial we're going to use [erlang.mk](https://erlang.mk) to setup quickly our environment, build our code and start or stop the project release.

Erlang.mk is very easy to setup: create a folder, put Erlang.mk in it, and write a Makefile:

`include erlang.mk`

For a step by step:

`$ mkdir luerl_demo`

`$ cd luerl_demo`

`$ curl https://erlang.mk/erlang.mk -o erlang.mk`

Create a Makefile and copy the next code snippet, there you can make the correct changes to reflect your project needs.

``` Makefile
PROJECT = ophelia
DEPS = luerl
include erlang.mk
```

`$ make`

From that point you can create an src/ folder or start using http://erlang.mk/ templates - [User guide](http://erlang.mk/guide/).

### Hello world
`$ git clone https://github.com/nonsensews/luerl_demo.git`

`$ cd luerl_demo`

`$ curl https://erlang.mk/erlang.mk -o erlang.mk`

`$ make`

`$ ./hello.sh`

### For the impatient
Show me the ships!

If you are looking for a good surprise, you need to first get [sdl2](https://www.libsdl.org) and [sdl_image](https://www.libsdl.org/projects/SDL_image/) installed on your machine then you'll be are ready for the real thing.

`$ cd ships`

`$ ./demo.sh`