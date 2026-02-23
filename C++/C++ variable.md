## I. Variables
- In [[C++]] programming language, variable is used to hold data and each must be specified with a type during its declaration, so that the compiler may know how much memory it must allocate for that variable.
- There are multiple different data types of variables in [[C++]]
	- Integer `int (32-bit)`: bit 31 for sign (`0: positive, 1: negative`), range `-2,147,483,648 - 2,147,483,647` 
	- Float `float (32-bit)`: single precision with 6-7 decimal digits (`0.1234567f`), bit 31 for sign, 8-bit for exponent and 23-bit for fractional part (mantissa) `sign*2^(exponent)*mantissa`. 
	- Double `double (64-bit)`: double precision with 15-16 decimal digits, bit 63 for sign, 11-bit for exponents, and 52-bit for fraction (mantissa).
	- Character `char (8-bit)`
	- Boolean `bool (8-bit)`
- Besides, [[C++]] also provides us some special keywords called `type modifier` that can give extra meaning to already exist data types such as
	- `short`
	- `long`
	- `signed`
	- `unsinged`
- We can also use `typedef` to create an alias to a pre-defined data types, e.g. `typedef unsigned int u_int32_t`
## II. Constant
- In [[C++]], constant variable `const` can not be modified, however, we actually can modify the value of a constant by modifying the value of the pointer that point to the constant variable on some compiler when the compiler is not optimized, but mostly this is defined as `undefined behavior` in `C++17,20`.
	- Nevertheless, if the compiler is optimized (`-O2`), we would not be able to modify the value of the constant variable even using the pointer. 
	- The constant variables will be contained in the `.rodata` section in the memory layout of a [[C++]] program.
### 1. Pointer to constant
- In [[C++]], when we have a pointer to a constant `const int *a`, we
	- Can not modify the value of the memory space pointed by the pointer.
	- Can change where actually the pointer is pointed to.
### 2. Constant pointer
- On the other hand, the constant pointer `int *const a` 
	- Can modify the value of the memory space where the pointer is pointed to.
	- Can not modify the memory address where the pointer is pointed to.
### 3. Constant pointer to a constant
- This is the combination of the above 2 cases `const int *const a`
	- We can not modify the value of the memory address where pointer point to.
	- We can not also modify where the pointer is pointed to.
### 4. Constant reference
- In [[C++]], instead of using pointer, we can use reference instead, which is similar to an alias of the actual variable (**but not allocate any memory at hardware level**), constant reference can be referenced to a constant variable or non-constant variable
```cpp
const double PI = 3.14;

const double& RI_REF = PI;
```
- The constant reference is used widely during passing the argument into the function, in the case which we do not want the passing argument to be modified in the function itself.
```cpp
int array_sum (const vector<int>& arr)
{
	int sum = 0;
	
	for (auto i : arr)
		sum += arr[i];

	return sum;
}
```
### 5. Constant expression
- This feature has been introduced in `C++11`, in which
	- value of the constant expression can not be modified.
	- value of the constant expression can be evaluated at compile time.
- The value of using `constexpr` is that we want to avoid calculation being done multiple time during run-time if we use normal function for calculation
	- Here if we use `constexpr`, the compiler will pre-calculate the value of the constant expression at compile-time.
```cpp
constexpr int sum (int& a, int &b)
{
	return (a + b);
}

constexpr int k = sum (100, 200);
```
### 6. Constant member function
- Constant member function is the function that ensure the `non-mutable` data members of an object are not changed, and only constant object can be capable of calling this kind of function.
```cpp
class MyLove
{
	private:
		char* name;
		mutable int love_count;
	
	public:
		MyLove (char *name)
		{
			this->name = name; 
		}
		
		char* get_name (void) const
		{
			return this->name;
		}
};

int main ()
{
	const MyLove my_love = MyLove("Minh Chau");
	
	cout << "My Love is " << my_love.get_name() << endl;
	return 0;
}
```