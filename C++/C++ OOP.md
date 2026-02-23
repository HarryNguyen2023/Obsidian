## I. Overview
- [[OOP]] stands for **Object-Oriented Programming**, a very important feature in modern programming languages such as [[C++]] or [[Python]], in which is mainly represented by an object called `class`, which contains related functions and variables of a feature.
- There are 4 main properties of [[OOP]]
	- Encapsulation
	- Abstraction
	- Inheritance
	- Polymorphism
## II. Class
- Class is the blueprint of the object, which contains associated variables and functions of the object.
```cpp
class SiteRouter
{
	private:
		int speed;
		int license_private_key;
	public:
		SiteRouter (int speed) {this->speed = speed;}
		int srt_license_check (int public_key);
}
```
- When a `class` is defined, only the specification of the object is define, and only when we declare an `object` of a class does the memory is actually allocated.
### 1. Constructor
- Constructor is a special member function of a `class`
	- Have the same name with the class.
	- Have no return type.
	- Called when the class object is declared.
	- Used for initialization of the class object.
- The constructor can be default `SiteRouter() = default;`, or used for initialize data members of an class object `SiteRouter(int s) : speed{s} {}`
- We also have the `copy constructor` that may be used to copy data member for an object to another object, and by `default` the [[C++]] compiler will automatically create a `default copy constructor` that does member-wise copy assignment. 
```cpp
SiteRouter(const SiteRouter& srt)
	: speed{srt.speed} {} 
```
- [[C++]] constructor can be overloaded similar to the way [[C++]] function is overloaded, each constructor with the same name but different number of arguments, or different type of arguments.
	- When the number or type of the arguments are passed during the declaration of a class object, the corresponding constructor will be called.
### 2. Destructor
- Opposite to the constructor, the destructor is a special member function that will be called automatically, when an object goes out of scope when we delete the object with the `delete` expression.
- In [[C++]], the destructor has the same name as that of the class and an associated `~` operator at the front of its name, and if we do not specific any user-define destructor, the compiler will automatically create a default destructor with an empty body.
	- In case our class involves resource handling like dynamic memory allocation, we have to define a destructor and deallocate the resources in the destructor body.
## III. Encapsulation
- **Encapsulation** or building of similar data members and functions that operate on the data inside of a single class, is one of a key features of [[OOP]].
- Encapsulation also restricts direct access to some of the objects' components (via using some keywords `private/protected` for data hiding)
	- Data hiding is a way of restricting the access of our data members by hiding the implementation details via using `access modifiers`
- In [[C++]], encapsulation helps us to keep related data and functions together, which
	- Make code cleaner and easier to maintain
	- Keep the internal state of an object safe from unintended modification.
### 1. Access modifiers
- Access modifiers is the technique that is used to perform data hiding, but we also need some of the member functions and member data accessible so that the hidden data can be manipulated indirectly.
- There are 3 access modifiers in [[C++]]
	- `public`
		- Create public members, that are accessible from any part of the program, by all other classes and functions.
	- `private`
		- Create private members, that can only be accessed from within the class.
		- There is an exception for accessing `private` members are `friend` functions and classes, which increase the flexibility and extensity of the code.
	- `protected`
		- Create protected data member and member functions that can only be accessed within the class or from the derived class that inherits the base class.
### 2. Friend functions and classes
- Even though there are up to 3 different access modifiers that provides multiple usage scenario for a [[C++ OOP]] class, we sometimes need to breaks these rule and allow us to access `private` member function and data from outside of the class.
#### a. Friend function
- A friend function can access the `private` and `protected` data of a class
- A friend function is useful when we want to make modification to hidden data of 2 different classes
```cpp
class className {
    ... .. ...
    friend returnType functionName(arguments);
    ... .. ...
}
```
#### b. Friend class
- When a class is declared a friend class, all member function of the fiend class become friend functions
```cpp
class ClassB;

class ClassA {
   // ClassB is a friend class of ClassA
   friend class ClassB;
   ... .. ...
}

class ClassB {
   ... .. ...
}
```
- Here, we can access all members of `ClassA` from inside of `ClassB`, but not vice versa since friend function is only granted not taken
## IV. Abstraction
- **Abstraction** in [[C++ OOP]] is the hiding of complex implementation details and showing only the essential features of an object to the outside world.
- The abstraction is a very important concept in programming, not only in [[OOP]], but can be implemented in non-[[OOP]] programming languages like C via constructing [[API]], since
	- Reduce the complexity for the user of the class
	- Lets us focus on what an object does instead of how it does it.
- The main difference between the encapsulation and the abstraction is that
	- **Encapsulation** is the technique for data hiding.
	- **Abstraction** is the result, that shows to user a simple and clean interface.
## V. Inheritance
![[Pasted image 20251205221028.png]]
- **Inheritance** is a mechanism where a new class (child/subclass) inherits the properties and behaviors (fields and methods) from an existing base class.
- **Inheritance** helps to facilitate
	- Reuse of code
	- Natural hierarchical classification (e.g. `Dog` and `Cat` both inherit from `Animal`)
- The `protected` access modifier is especially relevant when it comes to [[C++]] inheritance.
	- `protected` members are not accessible outside of the class, but they can be accessed by derived classes, friend classes/functions.
- In [[C++]], **Inheritance** can occurs in 3 different access mode using 3 different access modifier
	- `public`: make all of the members of the base class to remain its access property in derived class.
	- `private`: make all of the members of the base class to be private in derived class.
	- `protected`: make `public` and `protected` members of base class to be `protected` in derived class, while `private` remains as it is.
### 1. Multilevel inheritance
- In [[C++]], not only can we derive a class from the base class, but we can also derive another class from the derived class, which is considered as `multilevel` inheritance.
```cpp
class A { 
... .. ... 
};
class B: public A {
... .. ...
};
class C: public B {
... ... ...
};
```
### 2. Multiple inheritance
- A class in [[C++]] can be derived from more than one parent classes, which is called `multiple` inheritance
![[Pasted image 20251205222449.png]]
- The obvious problem with multiple inheritance occurs is absolutely the collision of function name or function `overriding`
	- Suppose both the `Mammal` and `Winged Animal` have the same function name `get_gender`, if we try to call the function using the object of the derived class, the compiler will throw and error since it doesn't know which function to call.
### 3. Hierarchical inheritance
- If more than one class is inherited from the base class, it's known as `hierarchical` inheritance, which is the upsize down of the multiple inheritance above
```cpp
class base_class {
     ... .. ...
}

class first_derived_class: public base_class {
     ... .. ...
}

class second_derived_class: public base_class {
     ... .. ...
}

class third_derived_class: public base_class {
     ... .. ...
}
```
### 4. Virtual inheritance
- Virtual inheritance is a technique that makes sure that the grandchild derived classes inherit only one copy of a base class's member function, which is similar to the use of `ifndef + define` macro in C during the include of a header file to avoid multiple inclusion, which will be considered as an error by the compiler.
![[Pasted image 20251205224336.png]]
```cpp
class Base {
... .. ...
};

class Derived1 : virtual public Base {
... .. ...
};

class Derived2 : virtual public Base {
... .. ...
};

class Derived3 : public Derived1, public Derived2 {
... ... ...
};
```
## VI. Polymorphism
- **Polymorphism** means an object may have many different shapes, and in [[C++ OOP]], it means that an member function of a derived class may have the same name to a function in its base class, and based on different usage scenario, they might behaves differently, for example
	- If we use the object of derived class to call that function name, it would point to the function of the derived class, or **the function of the base class is shadowed by the function of the derived class**.
		- To access the shadowed function, we may use resolution scope operator `::` to specify which function should we call.
	- If we use the pointer of the base class, pointing to an object of the derived class and call that function name, it would call the function of the base class.
		- To avoid this behavior, we may use a technique called `virtual` function, as we specify the function of the base class as `virtual`, then even use the pointer of the base class, it would call the function of the derived class.
		- Since `C++11`, it provides us a new keyword called `override` that is useful to avoid common mistakes (since the compiler would acknowledge us) while using virtual function such as
			- Function with incorrect names to the function in the base class
			- Function with different return types
			- Function with different parameters.
			- No virtual function is declared in the base class.
	- Another feature that [[C++ OOP]] is equipped for **Polymorphism** is `pure virtual function`, which are used when
		- A function doesn't have any use in the base class
		- The function must be implemented by all its derived classes.
	```cpp
	class Shape {
	    public:
	
	      // creating a pure virtual function
	      virtual void calculateArea() = 0;
	};
	```
	- A class containing a pure virtual function is called an **abstract class**.
- **Polymorphism** is very important in the concept of [[OOP]], since it provides us the way to make code more consistent in the meaning of our implementation detail.