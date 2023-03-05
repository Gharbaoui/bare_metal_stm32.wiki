# Analyzing object files

```
ELF is a standard file format for object files and executable files
a file format standard describes a way of organizing various elements
(data, read-only, bss, etc) of a program in different sections.
```
##### commands
- arm-none-eabi-objdump

#### Startup file

```
the startup file is responsible for setting up the right environment for the main user code to run
code written in startup file runs before main
startup file may include something related to the target processor
and is responsible of .data .bss initialization in RAM
```