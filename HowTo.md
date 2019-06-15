## Installation

The stm8ef-modbus repository uses a [Makefile](https://github.com/TG9541/stm8ef-modbus/blob/master/Makefile) to load a STM8 eForth release binary package. For executing the make targets a Posix environment (e.g. Linux, Windows10 WSL) is required (including a Python installation), but since the project uses Travis-CI for build and test automation the minimal development environment is a web browser. A containerized build chain is provided, which contains all tool dependencies except the STM8 flash utility [stm8flash](https://github.com/vdudouyt/stm8flash).

A local installation can be done with the following steps:
* clone the repository in a Linux environment
* `make depend` to load the upstream dependencies
* `make flash` to transfer the binary to a STM8Sx03F3 or STM8Sx03K3 µC
  * see [getting started](https://github.com/TG9541/stm8ef/wiki/Breakout-Boards#getting-started)
  * for other STM8S refer to [STM8 eForth](https://github.com/TG9541/stm8ef)
* `make load` to transfer and compile the Forth code
  * the serial Forth console interface is explained [here](https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets#other-target-boards)

Alternatively it's possible to copy-and-paste the Intel-hex binary dump from a [Travis-CI log](https://travis-ci.org/TG9541/stm8ef-modbus) with stm8flash manually or with a one-liner like this:

```
curl https://api.travis-ci.org/v3/job/501229916/log.txt | awk '/zip -r SWIMCOM-forth/ {ihx=1} ihx&&/^:[01]/' > travis.ihx
```
## Working with the code

Please be aware that the following folder contain upstream code that shouldn't be changed:

```
├── docs
├── lib
├── mcu
├── out
└── tools
```

In order to update upstream dependencies, run `make clean`.

Other make targets are:

```bash
    make clean
    make depend
    make target
    make flash
    make load
```
