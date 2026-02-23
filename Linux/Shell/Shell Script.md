## I. Overview
- For more information about the shell system, refer to [[Shell]].
- When we want to repeatedly execute a bunch of commands instead of having to manually enter each of the command, we can use the shell script file, which consists of our desired commands.
- ==Shell scripts are similar to the batch file in MS-DOS, and each script has the file extension '.sh'==.
- Each shell scripts include
	- Shell keywords
	- Shell commands
	- Functions
	- Control flow: loop, condition statement
- Shell scripts can be implemented in order to
	- Avoid repetitive work and automation
	- System admins use shell scripting for routine backups
	- System monitoring: automated periodic task
- Pros and cons of shell script
	- Pros:
		- The command and the syntax is exactly similar to the [[CLI]].
		- Writing shell script is much quicker than enter each of the command.
		- Quick start.
		- Interactive debugging
	- Cons:
		- Prone to costly errors, since it require strict syntax
		- Slow execution speed.
		- Not well-suited for large and complex task
		- Lack of data  structures supported for complex task
		- Difference of execution result on different Linux distribution
## II. Operation
- The creation and execution of a shell script is quite simple for familiar users of Linux
	- Creation of the script file
	```sh
	touch my_script.sh

	cat > my_script.sh
	```
	- Using text editors such as Vim and Nano to edit the content of the script
	```sh
	vi my_script.sh
	
	nano my_script.sh
	```
	- Provide execution right for the script
	```sh
	chmod +x my_script.sh
	```
	- Run the script
	```sh
	./my_script.sh
	```
## III. Syntax
### 1. Comment
- Single line comment
```sh
# Comment here
```
- Multi-line comment
```sh
'
Comment
here
'
```
### 2. Variables
- Shell script support the use of variables, and we need not to define the type of the variables during its declaration (similar to Python).
- Variable can be any type like integer, filename, string or some shell command itself, ==basically it is the pointer to the actual data stored in the memory==.
- There are 2 types of variables in shell script ==based on declaration==
	- System-defined: or environment variables, are generally capitalized, which can be list out using ==printenv== command.
	- User-defined: we can define a variable by typing its name and assign a value with = sign (==no white space on either side==),  and the variable can be accessed using the $ operator.
```sh
# Accessing an Environment Variable
echo $USER

# Creating and accessing User defined Variable
variable_name="Geeksforgeeks"
echo $variable_name
```
- We can delete the variable and its stored data from list of variables using 
```sh
#!/bin/bash  

var1="Devil"

unset var1
```
- We can set a value to be constant (or read-only)
```sh
#!/bin/bash  

var1="Harry"

readonly var1
```
- ==Based on the scope of the variable==, we can divide it into 3 types
	- ==Local variable==: variables which are specific to the current instance of shell, and used only in the shell or in a part of the shell (functions), but not available for the program or other shells started from within the current shell
	```sh
	local var_1
	```
	- ==Environment variable==: used to configure the behavior script and programs that are run by the shell.
	```sh
	export PATH=/usr/local/bin:$PATH
	```
	- ==Shell variable==: set by shell itself and help shell to work with functions correctly
```sh
	$PWD
	$HOME
	$SHELL
	$USER
```
### 3. Interpreter
- Since the shell must take the commands from the users and translates them into the kernel's understandable form, it must have an interpreter.
- ==The interpreter must be specified at the top of the script using the operator # (called the shebang line), and that interpreter must be installed on your OS==.
- Currently, ==BASH== in the default shell in most of the Linux Distribution and scripts written specifically for bash shell are called bash scripts.
```sh
#!/bin/bash

...
content
...
```
- The most famous question about shell interpreter must be the difference between bash script and shell script
	- Actually, ==BASH== is an upgraded version of the original shell, thus when using shebang such as ==#!/bin/bash==, it instruct the OS to use bash as a command interpreter.
	- Whereas, when using ==#!/bin/sh==, it instructs the internal system to start interpreting scripts
```sh
- #!/bin/sh: It is used to execute the file using sh, which is a Bourne shell, or a compatible shell

- #!/bin/csh: It is used to execute the file using csh, the C shell, or a compatible shell.

- #!/usr/bin/perl -T: It is used to execute using Perl with the option for taint checks.

- #!/usr/bin/php: It is used to execute the file using the PHP command-line interpreter.

- #!/usr/bin/python -O: It is used to execute using Python with optimizations to code.

- #!/usr/bin/ruby: It is used to execute using Ruby.
```
### 4. Operators
- ==Arithmetic comparison==
![[Pasted image 20250605223607.png]]
- ==String comparison==
![[Pasted image 20250605223638.png]]
![[Pasted image 20250607125058.png]]
- For example
```sh
#!/bin/bash

CUR_HOUR=$(date +%H)

if [ "$CUR_HOUR" -lt 10 ]; then
	echo "It's morning"
elif [ "$CUR_HOUR" -ge 10 ] && [ "$CUR_HOUR" -le 16 ]; then
	echo "It's afternoon"
else
	echo "It's evening"
fi
```
### 5. Conditional statement
- The conditional statement in [[Shell Script]] is also similar to that in normal programming languages
```sh
#!/bin/bash

# if-else
# Normal operation
if [ condition ]; then
#set of statements if the condition is true
elif [ condition ]; then
# set of statements if the condition here is true
else
#set of statements if the condition is false
fi

# Arithmetic operation
if(( condition )); then
#set of statements if the condition is true
elif(( condition )); then
# set of statements if the condition here is true
else
#set of statements if the condition is false
fi

# case
Name="Satyajit"  
case "$Name" in  
    #case 1  
    "Rajib") echo "Profession : Software Engineer" ;;  
      
    #case 2  
    "Vikas") echo "Profession : Web Developer" ;;  
      
    #case 3  
    "Satyajit") echo "Profession : Technical Content Writer" ;;  
esac
```
- Note
	- ==There must be the white space between the condition and each side of the bracket==.
	- ==The variable use in condition statement must be quoted to prevent error due to empty variable, word splitting and wildcard expansion==.
### 6. Loop
- Like other programming language, there are 2 types of loop in shell script
	- While loop
	```sh
	while [ condition ]
	do
	#set of statements
	done
	```
	- For loop
```sh
	for var in val1 val2 val3
	do
	#statements
	done
```
### 7. Positional argument
- They are the arguments or values which we pass to the shell script while executing the script
- They are accessed by variables $0, $1, $2, ..., and referenced by ${10}, ${11} and so on.
- Suppose we have the script
```sh
#!/bin/sh
echo "No of arguments is $#"
echo "Name of the script is $0"
echo "First argument is $1"
echo "Second argument is $2"
```
![[Pasted image 20250607113119.png]]
### 8. Function
- Function is a block of code that perform a specific task, which can be used multiple times in our program.
- During applying function, we must be careful with the scope of the variable
```sh
#!/bin/bash
#Basic function syntax
myfunc () {
	...
}

# Here is an example
isPrime() {
	local num=$1
	if (( num <= 1 )); then
        return 1
    fi

    for (( i=2; i<=num/2; ++i )); do
        if (( num % i == 0 )); then
            return 1
        fi
    done
    return 0
}

is_prime=$(isPrime "$1")
if [ "$is_prime" -eq 1 ]; then
	echo "$1 is a prime number"
else
	echo "$1 is not a prime number"
fi
```
### 9. Input & Output
- In bash script, to input and output with respectively use ==read== and ==echo== command
- For example
```sh
echo "Enter filename"  
read filename

if [ -e $filename ]
then
echo "$filename is exits on the directory"  
cat $filename

else
    cat > $filename
    echo "File created"
fi
```
- Beside, we can use operator > to redirect ==stdout== to a file
	- 2> can be used to redirect ==stderr==.
	- &> can be used to redirect both ==stdout== and ==stderr==.
	- >> can be used to append to a file.
- We must be careful with the use of single quote and double quote
	- ==Single quotes: Everything between single quotes is treated as a literal string. Variable names and most special characters are not expanded==.
	- ==Double quotes: Variables and certain special characters within double quotes are expanded. The contents are subject to variable substitution and command substitution==.
	```sh
	#!/bin/bash
	
	abcd="Hello"  
	echo '$abcd' # Output: $abcd  
	echo "$abcd" # Output: Hello
	```
### 10. Exit code of the command
- In [[Shell Script]], the exit code of a command can be set in range of 0-255, while 0 mean the command has be executed successfully.
- We can set the exit code by using command ==exit== in the script, and ==$?== to access the value of the exit code, for example
```sh
#!/bin/sh
read x
if [ $x -ne 10 ]
then
	echo failed
	exit 1
else
	echo passed
	exit 0
fi
```
![[Pasted image 20250607125342.png]]