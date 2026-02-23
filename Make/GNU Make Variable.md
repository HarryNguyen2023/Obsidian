## I. Overview
- In [[GNU Make]], variables are always strings.
- To reference a variable, it is recommended to use ${} or $()
- Single or double quotes have no special meaning but itself as a character in [[GNU Make Variable]], for example
```sh
SHELL=/bin/bash
printf=/bin/user/printf

my_love:=chau #Print out chau
my_love:='chau' #Print out 'chau'
love:
	printf ${my_love}
```
## II. Flavors and modifications
- in [[GNU Make]], there are 2 flavors of variable
	- Simply expanded (use :=): like normal imperative programming, ==only those defined so far get expanded, and allow us to append to a variable==.
	- Recursive (use =): ==only looks for the variables when the command is used, not when it is defined==.
```sh
# Recursive variable. This will print "later" below
one = one ${later_variable}

# Simply expanded variable. This will not print "later" below
two := two ${later_variable}

later_variable = later

all:
	@echo $(one) # Output: one later
	@echo $(two) # Output: two
```
- The ?= is used to set a variable if only they have not been set.
- The += is used to append string.
- We must be careful with space, since ==spaces at the end of the line are not stripped, but those at the start are==.
- To make a variable with a single space, use **$(nullstring)**
```sh
with_spaces = hello    # with_spaces has many spaces after "hello"
after = $(with_spaces)there

nullstring =
space = $(nullstring) # Make a variable with a single space.

all:
	@echo "$(after)"
	e@cho start"$(space)"end
```
- ==An undefined variable is always an empty string==.
## III. Override
- We can override variables that come from the command line by using `override`.
- `override` is **very useful in case we want to define different value for a same property in different [[Makefile]]s that can be chosen depend on user, for example if we want to run make for kernel version 4.14 only, we may override the KERNEL_VERS variable**.
```sh
# Overrides command line arguments
override option_one = did_override

# Does not override command line arguments
option_two = not_override

all:
	echo $(option_one)
	echo $(option_two)
```
## IV. Define
- `define` is another way to set value of a variable in [[GNU Make]], which has an unusual syntax which allows newline characters to be included in the value, which is convenient for defining both
	- ==Canned sequences (a sequence of commands useful in making various targets) of commands==
	- A section of [[Makefile]] syntax to use with ==eval== function.
- The variable name in define my contain function and variable references, which are expanded when the directive is read to find the actual variable name to use.
- ==The final newline before the endef is not included in the value==, thus, if we want our value to contain a trailing newline, we must include a blank line.
- We may omit the variable assignment operator if we prefer, and make sure we use the '=' and create a recursively-expanded variable.
- We can also nest the define directives and [[GNU Make]] will keep track of it and report an error if they are not all properly closed with `endef`.
```sh
define two-lines
	@echo foo
	@echo $(bar)
endef

# Equal to the following assignment
two-lines = echo foo; echo $(bar)
```
- Consider the above example
	- Since 2 commands separated by semicolon behave much like 2 separate shell commands.
	- ==Using 2 separate lines means [[GNU Make]] will invoke the shell twice, running an independent sub-shell for each line==.
	- If we want variable definition made with define to take precedence over command-line variable definition, we can use ==override==.
## V. Specific variable
- Variables can also be set for specific targets or specific target patterns
```sh
# Variable specific target
all: one = cool

all:
	echo one is defined: $(one)
other:
	echo one is nothing: $(one)

# Variable specific target patterns
%.c: one = cool

blah.c:
	echo one is defined: $(one)
other:
	echo one is nothing: $(one)
```