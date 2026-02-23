## I. Overview
![[Pasted image 20250619211335.png]]
- [[GNU Make]] is a type of build system used mainly for C/C++ programming languages, to support the build process of large project based on the GNU [[GCC]] compiler.
- Actually, [[GNU Make]] can be used beyond compilation too, when you need a series of instructions to run depending on what files have changed.
- The main goal of [[GNU Make]] is to compile whatever files needed to be compiled, **meaning that it must be able to keep track on which file that has been modified since the last build, and only compile those files to save time and resources**.
## II. Make syntax
### 1. Rule
- [[GNU Make]] uses a file or a series of files called [[Makefile]] in order to describe the instructions for the build process.
- Each [[Makefile]] mainly consists of set of rules with the following syntax
```Makefile
targets: prerequisites
	command
	command
	command
```
- The targets are the file names, separated by spaces, and only 1 target exists in a rule, used to specify the desired output of the rule.
	- ==If the target has not existed, the command will be absolutely processed==.
- The prerequisites or also called the dependencies, are also file names, and is the condition to decide whether do we need to recompile the target file.
	- ==Whenever, the last modification time of 1 of the dependencies are newer than that of the target, the command will be executed==.
- The commands, are a series of steps typically used to make the targets, and ==need to start with a tab character, not a space==.
- For example, we have a simple C program, and a simple make file
```c
prime_check.c
#include <stdio.h>

int main (int argc, char **argv)
{
	int i, input_num, prime = 1;

	printf("Input an integer: ");
	scanf("%d", &input_num);

	for (i = 2; i < input_num / 2; i++)
	{
		if (input_num  % i == 0)
		{
			prime = 0;
			break;
		}
	}

	printf ("%d  %s a prime number\n", input_num, 
			(prime) ? "is" : "is not");
	return 0;
}
```

```sh
prime_check : prime_check.c
	gcc prime_check.c -o prime_check
```
- Here, at the first time we run ==make==, since no target file name `prime_check` has ever been existed, the command will be executed to generate the target.
- However, if we not modify the `prime_check.c` and retry to run ==make== again, it will output ==make: 'prime_check' is up to date==, and not execute the command.
- ==The decision of whether the prerequisite has been modified is based on the filesystem timestamps==.
### 2. Make clean
- ==clean== is a special target used to removes the output of other targets, but actually it is not prohibited to be used for other functions.
- For example we add a clean rule to the above [[Makefile]]
```sh
prime_check : prime_check.c
	gcc prime_check.c -o prime_check

clean:
	rm -f prime_check
```
- Here when we call ==make clean==, it will remove the `prime_check` output target.
- However, if we happen to have a file name ==clean==, the make clean will not work as what we want. Thus, we should use ==.PHONY== to ensure the proper function of make clean
```sh
prime_check : prime_check.c
	gcc prime_check.c -o prime_check

.PHONY: clean
clean:
	rm -f prime_check
```
### 3. Variable
- For more information, refer to [[GNU Make Variable]].
### 4. Targets
#### a. All target
- If we want to make multiple targets and want all of them to run, we can make an ==all== target, which is the 1st rule by default if [[GNU Make]] is called without a target
```sh
all: monday tuesday wednesday

monday:
	touch monday
tuesday:
	touch tuesday
wednesday:
	touch wednesday

clean:
	rm -rf monday tuesday wednesday
```
#### b. Multiple targets
- ==When there are multiple targets for a rule, the commands will be run for each target==.
- The target name is contain in the variable $@.
```sh
all: f1.o f2.o

f1.o f2.o:
	@echo $@
	
# Equivalent to:
# f1.o:
	# @echo f1.o
# f2.o:
	# @echo f2.o
```
## III. Automatic variables and wildcards
### 1. Wildcards
- In [[GNU Make]], [[wildcard]] is a mechanism ==used to match multiple files or directories based on a pattern==, typically in the context of specifying prerequisites, targets or other file-related components in [[Makefile]].
- The [[GNU Make]] wildcard consists of 2 main type of characters
	- `*` character
	- `%` character
- ==The * character is mainly used in the wildcard function, and it is suggested to be used only with the wildcard function, since it will be left as it is, if there is no match file==.
```sh
# Print out file information about every .c
file print: $(wildcard *.c)
	ls -la $?

thing_wrong := *.o # Don't do this! '*' will not get expanded
thing_right := $(wildcard *.o)

all: one two three four

# Fails, because $(thing_wrong) is the string "*.o"
one: $(thing_wrong)

# Stays as *.o if there are no files that match this pattern :(
two: *.o

# Works as you would expect! In this case, it does nothing.
three: $(thing_right)

# Same as rule three
four: $(wildcard *.o)
```
- Meanwhile, % character has a very confusing usage
	- ==Matching mode==: matches one or more characters in a string, which this match is called the stem
	- ==Replacing mode==: it takes the stem that was matched and replaces that in a string (similar to C `printf` function)
	- `%` is most often used in pattern rule definitions and some specific functions.
### 2. Automatic variable
- There are some few commonly used automatic variables in [[GNU Make]]
```sh
hey: one two
# Outputs "hey", since this is the target name
	@echo $@

# Outputs all prerequisites newer than the target
	@echo $?
	
# Outputs all prerequisites
	@echo $^
	
# Outputs the first prerequisite
	@echo $<
	
	touch hey
	
one: 
	touch one
	
two:
	touch two 
	
clean:
	rm -f hey one two
```
## IV. Fancy rules
### 1. Implicit rules
- Some common implicit rule in [[GNU Make]]
	- Compiling a C program: a.o is made automatically from a.c with a command with the form 
	```sh
	$(CC) -c $(CPPFLAGS) $(CFLAGS) $^ -o $@
	```
	- Compiling a CPP program: a.o automatically from a.cpp with a command of the form
	```sh
	$(CXX) -c $(CPPFLAGS) $(CXXFLAGS) $^ -o $@
	```
	- Linking a single object file: a is made automatically from a.o by running the command
	```sh
	$(CC) $(LDFLAGS) $^ $(LOADLIBES) $(LDLIBS) -o $@
	```
- The important variables used by the implicit rules are
	- ==CC==: program for compiling C program, default gcc.
	- ==CXX==: program for  compiling CPP program, default g++.
	- ==CFLAGS==: Extra flags to give to the C compiler
	- ==CXXFLAGS==: Extra flags to give to the CPP compiler
	- ==CPPFLAGS==: Extra flags to give to the C preprocessor
	- ==LDFLAGS==: Extra flags to give to the compilers when they are supposed to invoke the linker.
- Here is an example
```sh
CC = gcc # Flag for implicit rules
CFLAGS = -g # Flag for implicit rules. Turn on debug info

# Implicit rule #1: blah is built via the C linker implicit rule
# Implicit rule #2: blah.o is built via the C compilation implicit rule, because blah.c exists
blah: blah.o

blah.c:
	@echo "int main() { return 0; }" > blah.c

clean:
	rm -f blah*
```
### 2. Static pattern rule
- Static pattern rules are another way to write less in a [[Makefile]]
```sh
targets...: target-pattern: prereq-patterns ...
	commands
```
- The essence is that the given target is matched by the target-pattern via a % wildcard.
	- Whatever is matched is called ==stem==.
	- Then ==stem== is substituted into the preqeq-patten, to generate the target's prerequisites.
```sh
objects = foo.o bar.o all.o

all: $(objects)
	$(CC) $^ -o all

# Syntax - targets ...: target-pattern: prereq-patterns ...
# In the case of the first target, foo.o, the target-pattern matches foo.o and sets the "stem" to be "foo".
# It then replaces the '%' in prereq-patterns with that stem
$(objects): %.o: %.c
	$(CC) -c $^ -o $@

all.c:
	@echo "int main() { return 0; }" > all.c

# Note: all.c does not use this rule because Make prioritizes more specific matches when there is more than one match.
%.c:
	touch $@

clean:
	rm -f *.c *.o all
```
### 3. Filter
- Filter function can be used along side of static pattern rule to match the correct files, for example
```sh
obj_files = foo.result bar.o lose.o
src_files = foo.raw bar.c lose.c

all: $(obj_files)
# Note: PHONY is important here. Without it, implicit rules will try to build the executable "all", since the prereqs are ".o" files.
.PHONY: all

# Ex 1: .o files depend on .c files. Though we don't actually make the .o file.
$(filter %.o,$(obj_files)): %.o: %.c
	@echo "target: $@ prereq: $<"
	
# Ex 2: .result files depend on .raw files. Though we don't actually make the .result file.
$(filter %.result,$(obj_files)): %.result: %.raw
	@echo "target: $@ prereq: $<"
	
%.c %.raw:
	touch $@

clean:
	rm -f $(src_files)
```
### 4. Pattern rule
- Pattern rule can be used in 2 ways
	- Define our own implicit rules
	- A simpler form of static pattern rule
- Pattern rule, similar to the static pattern rule, contains a % in the target, which will matches any non-empty string, and the other string match themselves.
```sh
# Define a pattern rule that compiles every .c file into a .o file
%.o : %.c
	$(CC) -c $(CFLAGS) $(CPPFLAGS) $< -o $@
```
## V. Commands and execution
### 1. Command
- Each command in [[GNU Make]] is run in a new [[Shell]] (or at least the effect is as such), which ==commands in the same line will be run in the same [[Shell]]==.
```sh
all:
	cd ..
	# The cd above does not affect this line, because each command is effectively run in a new shell
	@echo `pwd`
	
	# This cd command affects the next because they are on the same line 
	cd ..;@echo `pwd`
	
	# Same as above
	cd ..; \ @echo `pwd`
```
- In order to stop the @echo command from being printed, we add a @ sign before it.
```sh
all:
	@echo "This make line will not be printed"
	echo "But this will"
```
### 2. Default shell
- The default [[Shell]] in [[GNU Make]] is /bin/sh, but we can change this by changing the variable ==SHELL==, similar to the ==shebang== line in [[Shell Script]]
```sh
SHELL=/bin/bash

cool:
	@echo "Hello from bash"
```
### 3. Error handling
- To due with error during the compilation process, [[GNU Make]] provides us some flags such as
	- '-k' or ‘--keep-going’: [[GNU Make]] continue running even when it faces errors, which is helpful if we want to see all the errors of [[GNU Make]] at once (should only be used in development stage).
	- Add a '-' before a command to suppress the error.
	- Add '-i' or  ‘--ignore-errors’ to [[GNU Make]] to have this happen for every command.
### 4. Recursive use of make
- To recursively call [[Makefile]] in sub directories, we use the special variable ==$(MAKE)== instead of make, because it will pass the [[GNU Make]] flags for us.
```sh
new_contents = "hello:\n\ttouch inside_file"
all:
	mkdir -p subdir
	printf $(new_contents) | sed -e 's/^ //' > subdir/makefile
	cd subdir && $(MAKE)

clean:
	rm -rf subdir
```
### 5. Environment variable
- Similar to C, the variable defined in a [[Makefile]] is normally local to only that files, so it can only be used by other [[Makefile]] via including or by make it to be an environment variable using the ==export== command.
```sh
new_contents = "hello:\n\t@echo \$$(cooly)"

all:
	mkdir -p subdir
	printf $(new_contents) | sed -e 's/^ //' > subdir/makefile
	@echo "---MAKEFILE CONTENTS---"
	@cd subdir && cat makefile
	@echo "---END MAKEFILE CONTENTS---"
	cd subdir && $(MAKE)
	
# Note that variables and exports. They are set/affected globally. 
cooly = "The subdirectory can see me!"
export cooly
# This would nullify the line above: unexport cooly

clean:
	rm -rf subdir
```
- Another way is using the ==.EXPORT_ALL_VARIABLES== that will automatically export all variables to be environment variables.
```sh
.EXPORT_ALL_VARIABLES:
new_contents = "hello:\n\t@echo \$$(cooly)"

cooly = "The subdirectory can see me!"
# This would nullify the line above: unexport cooly

all:
	mkdir -p subdir
	printf $(new_contents) | sed -e 's/^ //' > subdir/makefile
	@echo "---MAKEFILE CONTENTS---"
	@cd subdir && cat makefile
	@echo "---END MAKEFILE CONTENTS---"
	cd subdir && $(MAKE)
	
clean:
	rm -rf subdir
```
### 6. Arguments
- There are multiple arguments for [[GNU Make]] that based on the build options of [[GNU GCC]], that can be referenced at: https://www.gnu.org/software/make/manual/make.html#Options-Summary.
## VI. Conditional statement
- The syntax of conditional statement of [[GNU Make]] is quite similar to that of [[Shell Script]].
```sh
foo = ok

all:
ifeq ($(foo), ok)
	@echo "foo equals ok"
else
	@echo "nope"
endif
```
- We can also use ==strip== function to check if the variable is empty
```sh
nullstring =
foo = $(nullstring) # end of line; there is a space here

all:
ifeq ($(strip $(foo)),)
	@echo "foo is empty after being stripped"
endif

ifeq ($(nullstring),)
	@echo "nullstring doesn't even have spaces"
endif
```
- We can also check if a variable has ever been defined before using ==ifdef/ifndef== similar to C programming language
```sh
bar =
foo = $(bar)

all:
ifdef foo
	echo "foo is defined"
endif
ifndef bar
	echo "but bar is not"
endif
```
- The special variable ==MAKEFLAGS== is the list of single flags passed into the make command line. Suppose we want to check if we calling make with option -g, we can as the following code
```sh
all:
# Search for the "-i" flag. MAKEFLAGS is just a list of single characters, one per flag. So look for "g" in this case.
ifneq (,$(findstring g, $(MAKEFLAGS)))
	echo "g was passed to MAKEFLAGS"
endif
```
## VII. Function
- For more information about built-in function supported by [[GNU Make]], refer to [[GNU Make Function]].
## VIII. Other features
### 1. Include
- The ==include== directives tell [[GNU Make]] to read one or more other [[Makefile]]s.
```sh
include filenames ...
```
- This feature is very useful in a system of very large and complex software, that include several folder and several flags to decide which options should we build and which is not, for example in the [[SDK]] that support many family of chips, or in a [[Middleware]] that supports multiple different features.
### 2. Vpath directive
- The ==vpath== is used to specify where some set of prerequisites exist.
- The format is ==`vpath <pattern> <directories, space/colon separated>`==
- We can also do this globally with the environment variable ==VPATH==.
```sh
vpath %.h ../headers ../other-directory

# Note: vpath allows blah.h to be found even though blah.h is never in the current directory
some_binary: ../headers blah.h
	touch some_binary
	
../headers:
	mkdir ../headers
	
# We call the target blah.h instead of ../headers/blah.h, because that's the prereq that some_binary is looking for
# Typically, blah.h would already exist and you wouldn't need this.
blah.h:
	touch ../headers/blah.h
	
clean:
	rm -rf ../headers
	rm -f some_binary
```
### 3. Multiline
- The backlash '\' allow us to use multiple lines when the commands are too long.
```sh
some_file:
	@echo This line is too long, so \
		  it is broken up into multiple lines
```
### 4. .PHONY
- Adding ==.PHONY== to a target will prevent [[GNU Make]] from confusing the phony target with a file name.
- To ensure everything work correctly, it is suggested to add ==.PHONY== for ==all clean== rules.
### 5. .DELETE_ON_ERROR
- In [[GNU Make]], the tool will stop running a rule (and will propagate back to prerequisites) if a command returns a nonzero exit status.
- ==.DELETE_ON_ERROR== will delete the target of a rule if the rule fails in this manner, and it will delete all targets, not just the one it is before like ==.PHONY==.
- It is a good idea to always use this, even though [[GNU Make]] does not do this for historical reason.
```sh
.DELETE_ON_ERROR:
all: one two

one:
	touch one 
	false
	
two:
	touch two
	false
```
## IX. Example
```sh
# Thanks to Job Vranish (https://spin.atomicobject.com/2016/08/26/makefile-c-projects/)
TARGET_EXEC := final_program

BUILD_DIR := ./build
SRC_DIRS := ./src

# Find all the C and C++ files we want to compile
# Note the single quotes around the * expressions. The shell will incorrectly expand these otherwise, but we want to send the * directly to the find command. 
SRCS := $(shell find $(SRC_DIRS) -name '*.cpp' -or -name '*.c' -or -name '*.s') 

# Prepends BUILD_DIR and appends .o to every src file
# As an example, ./your_dir/hello.cpp turns into ./build/./your_dir/hello.cpp.o 
OBJS := $(SRCS:%=$(BUILD_DIR)/%.o)

# String substitution (suffix version without %).
# As an example, ./build/hello.cpp.o turns into ./build/hello.cpp.d
DEPS := $(OBJS:.o=.d)

# Every folder in ./src will need to be passed to GCC so that it can find header files
INC_DIRS := $(shell find $(SRC_DIRS) -type d)
# Add a prefix to INC_DIRS. So moduleA would become -ImoduleA. GCC understands this -I flag
INC_FLAGS := $(addprefix -I,$(INC_DIRS))

# The -MMD and -MP flags together generate Makefiles for us!
# These files will have .d instead of .o as the output.
CPPFLAGS := $(INC_FLAGS) -MMD -MP

# The final build step.
$(BUILD_DIR)/$(TARGET_EXEC): $(OBJS)
	$(CC) $(OBJS) -o $@ $(LDFLAGS)

# Build step for C source
$(BUILD_DIR)/%.c.o: %.c
	mkdir -p $(dir $@)
	$(CC) $(CPPFLAGS) $(CFLAGS) -c $< -o $@

# Build step for C++ source
$(BUILD_DIR)/%.cpp.o: %.cpp
	mkdir -p $(dir $@)
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) -c $< -o $@

.PHONY: clean
clean:
	rm -r $(BUILD_DIR)

# Include the .d makefiles. The - at the front suppresses the errors of missing Makefiles. Initially, all the .d files will be missing, and we don't want those # errors to show up.
-include $(DEPS)
```

