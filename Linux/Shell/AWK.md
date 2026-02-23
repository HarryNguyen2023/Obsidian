## I. Overview
- [[AWK]] (Aho, Weinberger, and Kernighan), named after its developers, is a scripting language used for manipulating data and generating reports, which is normally used in [[Shell Script]].
- [[AWK]] utility command requires no compiling and allows the user to use variables, numeric functions, string functions, and logical operators.
- Thus, [[AWK]] allows programmer to write tiny but effective programs in the form of statements that ==define text patterns that are to be searched for in each line of the document and the action that is to be taken when a match is found within a line==.
	=> It is mostly used for pattern scanning and processing, to perform specific actions.
```sh
awk options 'selection _criteria {action }' input-file > output-file
```
![[Pasted image 20250608121257.png]]
## II. Operation
- [[AWK]] operations includes
	- Scans a file line by line
	- Splits each input line into fields
	- Compares input line/fields to pattern
	- Perform actions on matched pattern.
### 1. Print all line
- Print all line of a file name viettel_employee.txt
```sh
awk '{print}' viettel_employee.txt
```
### 2. Search and print line with a keyword
- Suppose we want to print all the line with keyword ==engineer== in the file viettel_employee.txt
```sh
awk '/engineer/ {print}' viettel_employee.txt
```
### 3. Print specific column
- For each record (line), the [[AWK]] command splits the record delimited by white space character by default and stores it in the $n variables. For example, if a line has 4 words, it will be stored in $1, $2, $3 and $4 respectively, while $0 will represent the whole line
- Suppose we want to print the 1st and the 4th column of the file
```sh
awk '{print $1,$4}' viettel_employee.txt
```
### 4. Built-in variables
- [[AWK]] includes some built-in variable that support the program
	- ==NR==: NR command keeps a current count of the number of input records. Remember that records are usually lines. Awk command performs the pattern/action statements once for each record in a file. 
	- ==NF==: NF command keeps a count of the number of fields within the current input record. 
	- ==FS==: FS command contains the field separator character which is used to divide fields on the input line. The default is "white space", meaning space and tab characters. FS can be reassigned to another character (typically in BEGIN) to change the field separator. 
	- ==RS==: RS command stores the current record separator character. Since, by default, an input line is the input record, the default record separator character is a newline. 
	- ==OFS==: OFS command stores the output field separator, which separates the fields when Awk prints them. The default is a blank space. Whenever print has several parameters separated with commas, it will print the value of OFS in between each parameter. 
	- ==ORS==: ORS command stores the output record separator, which separates the output lines when Awk prints them. The default is a newline character. print automatically outputs the contents of ORS at the end of whatever it is given to print.
- For example, print all the line from 3 to 6 in a file
```sh
awk 'NR==3, NR==6 {print NR,$0}' viettel_employee.txt
```
- Find the length of the longest line present in the file
```sh
awk '{if (length($0) > max) max = length($0)} END {print max}' viettel_employee.txt
```
- Print the length of the file
```sh
awk 'END {print NR}' viettel_employee.txt
```

