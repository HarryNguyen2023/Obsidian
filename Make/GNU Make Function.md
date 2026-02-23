## I. Overview
- Function is [[GNU Make]], is mainly used for text processing.
- Function mostly has the syntax of ==$(fn argument1,argument2,...)==, notice that except the first argument, we ==MUST not== include spaces between arguments, for example
```sh
comma := ,
empty:=
space := $(empty) $(empty)
foo := a b c

# Valid syntax
bar_valid := $(subst $(space),$(comma),$(foo))
# Invalid syntax
bar_invalid := $(subst $(space), $(comma) , $(foo)) # Watch out!

all: # Output is ", a , b , c". Notice the spaces introduced
	@echo valid substitution $(bar_valid)
	@echo invalid substitution $(bar_invalid)
```
- [[GNU Make]] has a small amount of pre-defined function such as wildcard, subst, ..., and user can also define our own functions.
## II. String handling function
### 1. $(subst from,to,text)
- Perform a textual replacement on the input text *text*: each occurrence of *from* is replaced by *to*
```sh
$(subst ee,EE,feet on the street)

# Output ‘fEEt on the strEEt’.
```
### 2. $(patsubst pattern,replacement,text)
- Finds whitespace-separated words in *text* that match *pattern* and replaces them with *replacement*.
- *Pattern* may contain a '%' which acts as a wildcard, matching any number of any characters within a word.
- If the *replacement* also contains a '%', the '%' is replaced by the text that matched the '%' in *pattern*.
```sh
$(patsubst %.c,%.o,x.c.c bar.c)
# Is equivalent to
OBJ=x.c.c bar.c
$($(OBJ):%.o=%.c)

# Output value
‘x.c.o bar.o’
```
### 3. $(strip string)
- This function is used to remove leading and trailing whitespace from string and replaces each internal sequence of one or more white space characters with a single space.
```sh
$(strip a  b c  )

# Equal to
'a b c'
```
- This function is useful if used in conjunction with conditionals, especially when comparing with empty string.
### 4. $(findstring find,in)
- Search in the string *in* for the occurrence of *find*, otherwise the value is empty, we can use this function in a conditional to test the presence of a specific substring in a given string.
```sh
$(findstring a,a b c)
# Result is 'a'

$(findstring a,b c)
# Result is empty string
```
### 5. $(filter pattern…,text)
- Return all whitespace-separated words in *text* that do match any of the *pattern* words, removing any word that does not match.
- The *pattern*s are written using '%', just like the patterns used in the ==patsubst== function.
```sh
sources := foo.c bar.c baz.s ugh.h
foo: $(sources)
        cc $(filter %.c %.s,$(sources)) -o foo
```
### 6. $(filter-out pattern…,text)
- Is the opposite function of the above ==filter== function, which return whitespace-separated word in *text* that does not match the *pattern*.
```sh
objects=main1.o foo.o main2.o bar.o
mains=main1.o main2.o
$(filter-out $(mains),$(objects))
```
### 7. $(sort list)
- Sorts the words of *list* in lexical order, removing duplicates words, the output is a list of words separated by single spaces.
```sh
$(sort foo bar lose)
# Output value is 'bar foo loose'
```
### 8. $(word n,text)
- Return the *nth* word of the *text*, and the legitimate values of *n* start from 1.
- If *n* > number of words in *text*, the value is empty.
```sh
$(word 2,foo bar baz)
# Output value is 'bar'
```
### 9. $(wordlist start,end,text)
- Returns the list of words in *text* starting from word *s* and ending with word *e*.
- The legitimate of *start* start from 1, *end* may start from 0.
- If *start* > the number of words in *text*, the value is empty.
- If *end* > the number of words in *text*, words up to the end of *text* are returned.
- If *start* > *end*, nothing is returned.
```sh
$(wordlist 2,3,foo bar baz)
# Output value is 'bar baz'
```
### 10. $(words text)
- Return the number of words in *text*.
### 11. $(firstword names…)
- The value is the first name in s series of *names*, separated by whitespace
```sh
$(firstword foo bar)
# Output is 'foo'
# Equal to $(word 1,foo bar)
```
### 12. $(lastword names…)
- Return the last name in the series of *names*, separated by whitespace.
```sh
$(lastword foo bar)
# Output is 'bar'
# Equal to $(word words(foo bar),foo bar)
```
## III. Foreach function
- This function converts one list of words (separated by spaces) to another with a specified property.
```sh
foo := who are you
# For each "word" in foo, output that same word with an exclamation after
bar := $(foreach wrd,$(foo),$(wrd)!)

all:
	# Output is "who! are! you!"
	@echo $(bar)
```
## IV. Call function
- This function is used to support creating basic user-defined functions, by creating the variable, and using the parameters such as $(0), $(1), ...
- When we use the ==call== function, we must specify the value of the parameters we want to pass into our pre-defined function.
```sh
sweet_new_fn = Variable Name: $(0) First: $(1) Second: $(2) Empty Variable: $(3) 

all:
	# Outputs "Variable Name: sweet_new_fn First: go Second: tigers Empty Variable:"
	@echo $(call sweet_new_fn, go, tigers)
```
## V. Shell function
- This function is similar to the normal call to the [[Shell]], but it will replaces newlines with spaces, which cause the display very ugly.
```sh
all:
	@echo $(shell ls -la)
	# Very ugly because the newlines are gone!
```
