# New Java Programmers
## Getting Started
* Codecademy
  * If you don’t have an account, sign up for one
  * Things to focus on:
    * Data types (int, double, String, etc)
    * How to define a variable.   
    * Using methods
    * Defining methods
    * Using classes
    * Defining classes
  * _**WARNING**_: Codecademy is really picky about spaces, indentation, variable and method names, etc.   **DON’T** let this get you down.   It will be frustrating, but consistency and coding standards are important.   It’s like writing a research paper.    There are certain rules you follow to make the paper easier to read.
* Park Center Golden Pirates Training Wiki
  * This is another way to learn some of the basics needed for robotics.   It’s still in the early stages, but should help some.
  * [Training Repository](https://github.com/AuPiratesFIRST/Training-Team3291-TrainingLessons)

## Programming
### Object-Oriented Programming
Here is a good article on object-oriented programming and what it is: https://www.educative.io/blog/object-oriented-programming

### Scope
Codecademy has a great article on scope located here: https://www.codecademy.com/article/variable-scope-in-java

An attempt at an analogy for scope.   You have a house with a yard.   The yard has a fence.   The fence stops people from accessing the items on your side of the fence.   This would be like a class level scope.   Things on the inside of the fence can be accessed by any layer inside the fence.   The house, rooms, etc.

The house is another layer.   Things in the house can’t be accessed from the yard, but can be accessed from the rooms in the house.   You could bring the lawnmower in from the yard, but you wouldn’t have to.  This would be like method level scope.

WIthin the house are rooms.    For example, the odds of one of the beds being accessed from outside of the bedroom are pretty slim.   So you can confidently say that the bed is only accessible in the bedroom. Toilet only exists in the bathroom. This would be an example of block scope.

You can add access modifiers to this.
* private - would be added to things that don’t leave the room, house, or fence.    Arguably, there’s no reason for your lawnmower to leave the yard, but you could bring it into the house or a room.  Silly, but you could.
* public - would be added to things that can leave rooms, the house, or the yard.   You bring your laptop or chromebook to school.
* protected - would be like an apartment complex.    The apartment building is like the fence in the previous analogy.   Each apartment represents a person’s house.   Each apartment has different rooms.    But, an apartment might have a laundry room or a pool.   Things that aren’t accessible outside of the apartment, but accessible by each “house”.   protected allows each class (“house”) in the package (“apartment”) access to those areas, but thinks outside the package can’t.
* default - is rarely used, but be aware of it.

### Variables
#### What Are Variables?
Variables are like variables in math or like words in a language.   Let’s start with the math example.

```
x = 2

2x + 1 = 5
```

We’re storing the value 1 in the “x” variable.   When we need to solve the formula, we replace “x” with 2.   So we get:

`2x + 1 = 5`

`(2 * 2) + 1 = 5`

`4 + 1 = 5`

`5 = 5`

Language is the same way.    We have words that have certain definitions.    For example, the word “cat” means “a small domesticated carnivorous mammal with soft fur, a short snout, and retractable claws. It is widely kept as a pet or for catching mice, and many breeds have been developed.”   We know that’s what “cat” means, but it’s a placeholder for the definition.

It seems silly, but you could replace “cat” in the sentence with the definition:

I see the cat.

I see the small domesticated carnivorous mammal with soft fur, a short snout, and retractable claws. It is widely kept as a pet or for catching mice, and many breeds have been developed.

An article on variables: https://www.w3schools.com/java/java_variables.asp


### Data Types
Most programming languages require you to identify the variable’s data type.   A data type is like parts of speech in English.    The definition of parts of speech is “a category to which a word is assigned in accordance with its syntactic functions. In English the main parts of speech are nouns, pronouns, adjectives, determiners, verbs, adverbs, prepositions, conjunctions, and interjections.”

So to go back to our cat example. A cat is a noun. Noun is the data type of cat. In programming, it would look like this: 

Noun cat;

There are a lot of data types in Java, but the basic ones you’ll use are:
* int (integer)
* double (float)
* boolean (true/false)
* String

To declare a variable in Java would look like this:

`int numberOfPieces;`

What this line says is that numberOfPieces is an integer.   All variables, in Java, require a data type.   Further down we’ll discuss Classes.   Classes are, also, data types.


### Naming Conventions

Variables can be named anything.   Typically, you want to create a variable name that is meaningful for what it is used for.    We could have code looks like this:

`int x = 2;`
`String y = “Hello World”`
`double z = 1.7823912312`

Instead it would be better to have the following:

`int deviceCount = 2;`
`String message = “Hello World”;`
`double motorRatio = 1.7823912312;`

As you can see the second set of variable definitions mean a lot more when reading it then the first set.   In the first set, what is “x”?   What is it used for?   

In the second set, it’s clear that “deviceCount” is the number of devices, “message” is some sort of message, and “motorRatio” is a value for a constant motor ratio possibly used in a calculation somewhere in the code.

Both sets are valid code, but one has more depth and meaning when reading the code.   

There are a few different styles: 
* snakecase - For example, deviceCount in our previous example would be device_count in snakecase
* pascalcase - deviceCount in our previous example would be DeviceCount
* camelcase - deviceCount is already in camel case.

More information can be found here: https://curc.readthedocs.io/en/latest/programming/coding-best-practices.html#variable-naming-conventions

As a developer for many years, I’ve found that camelcase has more flexibility and readability, but the navigation team should decide.   As long as everyone uses the same naming conventions, it doesn’t matter because then everyone can easily read the code.


### If / If-Else / If-Else If-Else Statements
“If statements” are also called conditional statements.   The containing code is executed when the condition is true.

Here is a good article: https://www.w3schools.com/java/java_conditions.asp#:~:text=Java%20has%20the%20following%20conditional,the%20first%20condition%20is%20false


### Loops
Loops are what they sound like.    A loop will continue until a condition is met.   It’s like doing the mile run in gym class.    You run laps until you’ve reached the number of laps that equals a mile and then you can stop.

Loops are used in programming to do repetitive tasks.   For example:

Multiplication is just addition in a loop.   

4x5 is the same as saying 4 + 4 + 4 + 4 + 4

Robotics has a built series of loops to check the status of sensors, inputs, and other hardware.   What runs in these loops is determined where you place code.    We’ve found in the past that using loops in our code causes problems.    Code we thought should run doesn’t, we get strange results, strange errors, and more.

Loops are incredibly useful and are used, just not in a way we code for.   I still believe there’s a use for it in robotics, but we haven’t found it yet.


### Methods
A method is a group of code that does common functionality.  A method is similar to loops.   It’s functionality that you want to be consistently repeatable.     So let’s take the multiplication loop.
`A = 5`
`B = 4`
`Count = 0`
`Total = 0`

`While ( Count < B ) {`
	`Total = Total + A;`
	`Count += 1;`
`//Does the same thing in both lines of code but += is faster`
`}`
But in order to do this loop again, you have to change the numbers and run through it again, but if you create a method for this, you can just pass in new numbers and it will multiply again.

`method multiplication(A, B) {`
	`Count = 0;`
	`Total = 0`

	`While (Count < B) {`
		`Total += A;`
		`Count += 1;`
	`}`
	`return Total;`
`}`

`// Run the method with 4 and 5`
`Result = multiplication(4, 5);`
`print( Result ) // prints 20`

`// Run the method with 2 and 8`
`Result = multiplication(2, 8)`
`print( Result ) // prints 16`

Using methods allows you to reuse functionality.   This is a simple example, but methods can be more complex than that.    We can have a method that drives the robot forward, turn, and then fires a shot.

Here is a more official definition: https://www.w3schools.com/java/java_methods.asp#:~:text=A%20method%20is%20a%20block,are%20also%20known%20as%20functions.


### Classes
Classes are an even further way to put more common functionality together for re-use.   A class usually contains all the items related to a thing.  
Let’s take a look at an animal.    What makes an animal an animal?

* Does it have fur?
* Does it make a sound?
* What color is it?

If we were to make this a class it might look something like this:

`Animal {`
	`boolean fur;`
	`boolean sound;`
	`string color;`

	`method setFur( hasFur ) {`
		`fur = hasFur;`
	`}`

	`method getFur() {`
		`return fur;`
	`}`

	`method setSound( makesSound ) {`
		`sound = makesSound;`
	`}`

	`method getSound() {`
		`return sound;`
	`}`

	`method setColor( whatColor ) {`
		`color = whatColor;`
	`}`

	`method getColor() {`
		`return color;`
	`}`
`}`

So now we’ve defined our Animal class we can define a few different animals

`cat = new Animal();`
`cat->setFur( true );`
`cat->setSound( true );`
`cat->setColor( “orange” );`
`dog = new Animal();`
`dog->setFur( true );`
`dog->setSound( true );`
`dog->setColor( “light brown” );`

`snake = new Animal();`
`snake->setFur( false );`
`snake->setSound( true );`
`snake->setColor( “red” );`

Using classes that contain functionality and attributes related to our thing, allows for consistency, re-usability.    We will talk about constructors next to make this even more usable.


### Constructors
Class constructors allow you to make a class even more reusable.    A constructor allows you to set the attributes of a class when the class object is created.    Let’s add the following method to the Animal class we created.

`method constructor( hasFur, makesSound, whatColor ) {`
	`fur = hasFur;`
	`sound = makesSound;`
	`color = whatColor;`
`}`

Without the constructor method we defined a cat like:

`cat = new Animal();`
`cat->setFur( true );`
`cat->setSound( true );`
`cat->setColor( ‘orange’ );`

With a constructor that changes to:

`cat = new Animal( true, true, ‘orange’ );`

Technically, the original class has a default constructor that takes no parameters, Animal(), and sometimes that’s useful.   We will be using FTC/FRC java classes where this is the case.  They are actually default configurations of classes that we don’t need to change.   Other times we might change these, it all depends on the situation.


### Comments
Comments in code are just as important as naming conventions mentioned above.   Most of the time if you use good naming conventions, the code self documents itself.  Sometimes even with clearly defined names and coding it’s difficult to tell what the code is doing or why.   The why is very important.   Coding languages need a way to identify what is code and what is comment.   Like the other things you’ve seen so far, there is a keyword or in this case symbols.   There are two ways to show comments.

Single line comments can be expressed with ‘//’  or 2 forward slashes.   An example of this is:

// This is a code comment.   This line is ignored as a comment.
This line is not a code comment.   Since it’s not code it will cause a failure

Single line comments are good for quick explanations.   Think of them like a Tweet or a quick text to relay information.

If a single line comment is not enough to explain what the code is doing then you can use block comments.   

Block comments can be expressed with a start character set ( /* ) and an end character set ( */ ) to denote the beginning and end of the comment.   For example:

`/*`
 `* This is a block comment.  `
 `* I have a lot to say about how this works, but I can’t fit it all on one line.   `
 `*/`

Comments shouldn’t be used to describe code that’s easy to figure out.   Comments should be used to explain code that doesn’t explain itself and explain what reasoning went into this particular decision.
