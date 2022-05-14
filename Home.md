# FLL-td
## Linux and WSL
### Requirements
 - git
 - make
 - arm-linux-gnueabi-gcc

To install required packages on debian/ubuntu (apt) based systems, use:
```sh
sudo apt-get install git make libc6-armel-cross libc6-dev-armel-cross binutils-arm-linux-gnueabi libncurses5-dev build-essential bison flex libssl-dev bc gcc-arm-linux-gnueabi g++-arm-linux-gnueabi
```
### Quickstart
Clone,
```sh
git clone https://github.com/TatranskiDravci/FLL-td.git
cd FLL-td
```
initialize build directory,
```sh
make init
```
and build all targets,
```sh
make
```
### Makefile
To create build instructions for `runX.c`, use this template:
```make
runX: runX.c sensor.c motor.c shifter.c base.c module.c move.c pid.c
	$(CC) $^ -o build/runX
```
To clean `build/` directory, use `make clean`.
## Include
To include all higher-level functions and types, use
```c
#include "base/base.h"
#include "base/move.h"
#include "base/pid.h"
#include "base/color.h"
#include "shifter/shifter.h"
#include "shifter/module.h"
```
if the directories `base/` and `shifter/` are in the same folder as the main file.