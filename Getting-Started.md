# Introduction
Programmable mod gives you a whole host of features to play around with, from maneuvering the vessel to editing values on parts. But before you can do all that, lets start with something simple. You will first want to right click on the computer and click "open code editor" to get started.

# Hello World!
Lets get started with the basics, the classic Hello World script.
First, we'll start off by importing the `computing` library, since it has what we need for logging.

```
import computing
```

Steel is centered around libraries and what they store, every component of steel has its own libraries. These libraries contain everything from Functions to Types.

Next, we will use the `log` Function provided to us by the `computing` library to put something on the computer's log.
```
import computing

log("hello world!")
```

Now though, why does this work? Well, Steel is comprised of Functions, a Function is a list of instructions for a computer to do grouped together. These instructions require things to work however, here the `log` Function requires a string(which is declared through quotations) to work. With that, the `log` function instructs the computer to append the string to the end of the log.

## Compiling the script
Scripts cannot just be executed in this state however, computers need to have the script compiled in order to understand what to do. What is compilation however?
Compilation is the process of assembling executable instructions out of raw user input. Put simply, its translating your instructions to something the computer can understand. 
Don't let the complexity of it deceive you however, it is quite simple to do. All you need to do is right click the computer, click compile, and assuming the script is proper it should now be ready to start executing.
If something does go wrong, you can check the computers log. The log can be opened by right clicking the computer and clicking the open log button

## Executing the script
Running the script is even simpler than that, you just click the button next to "Execution:" so that its enabled in the parts right click menu. Your log should now be flooding with hello worlds(might want to turn the computer off after a short bit)

## Adding more to your script

Lets try something a little more complicated, now we are going to print the current time after we log hello world. To do this, we first need to add a new `import`, this time for the kerbnet. Like so:
```
import computing
import kerbnet
```

The kerbnet library gives us the `KERBNET` global term. Terms store values, so for example a `string` term could store the string we inputted to the `log` function earlier.
Lets declare our own term, assigning it from the `KERBNET` term's `time` field. The `time` field on the `KERBNET` term is a float, so we will declare a new float term from it like so:
```
float time = KERBNET.time
```

Now, what exactly is happening here? Well, in order to declare a term we must first state the type and name of the term to the left side of the equal sign. Here the type is a float, so a number with a decimal point. The name is time. To the right side of the equal time we have where we will get the value for our new `time` term from, here it is `KERBNET.time`. 
The dot in `KERBNET.time` indicates we are getting something from the `KERBNET` term, and time is the name of the field we are getting from it. Fields are values stored inside terms.

However, we can't just log our float, we need to first convert it to a string. To do that, we can use the `to_string` function to create a new string term, like so:
```
string str = to_string(time)
```

Here we give the `to_string` function the name of our term, `time`, which means it will get the value from there and pass it to the Function.

All types in Steel except for `term` are based on another type, think of it as a family tree. `term` is the first item in the tree, and all other individuals in the tree inherit from `term`. `float` for example inherits from `number`, which inherits from `term`. Any child can be assigned to their parent, but parents cannot be assigned to their children(for example, you can assign a `float` to a `term` value, but not the other way around).
This is seen here in the `to_string` function, it accepts an input of `term`, which because all types inherit from `term`, it effectively accepts any term of any type.

## More on Inputs
By now, your script should look a little like this:
```
import computing
import kerbnet

log("hello world!")

float time = KERBNET.time
string str = to_string(time)
log(str)
```

Now though, just logging a number which represents the time is boring! Lets add some extra text to it. We can remove the term `str` and the log Function that uses it, we won't be needing them anymore.
This time we will be using the `concat` Function. `concat` is short for concatenation, which is the process of joining a series of items together to form a string. 
The `concat` Function is unique to other functions with its inputs, as it makes use of the `params` feature. Specifically, concat has 2 inputs: `string`, and `params Array<term>`. 
This is quite a mouthful, so we will go through this series of inputs one by one:
* `string` is the string to concatenate pretty simple. 
* an `Array<>` is a collection or list of something, in this case its a collection of `term`s. 
* `params` when in the context of an array Input means that you can have however many inputs of the `Array<>`'s contained types. So for example here with the `concat` Function, it means you can input as many terms as you would like(within reason), so you could just have a single string or you could have 5 strings floats and other various types.

With that out of the way, lets get to work. We will first want to make our concatenated string and assign it to a term. To do this we will do as we did before with the `to_string` Function, only instead with the message we want and the time. `concat` automatically converts its inputs to strings, so we won't need to worry about converting our number to a string.

Steel is a 0 index based language, meaning all collections start at 0, as opposed to 1. So the first item in an `Array<>` will be at position 0. `concat` figures out what to place where by replacing the numbers in brackets with their associated positions, so `"{0}"` will replace it with the first `params Array<term>` input. Like so:
```
string str = concat("the time is: {0}", time)
```

Now we can just log the term `str` and have our result, but this code could be simplified much more. 
Instead of always needing to assign to a term, we could instead just directly pass our `concat` call as an input, like so:
```
log(concat("the time is: {0}", time))
```

It is generally advised to do this, as it can save on tokens and on execution time.

## Finale
And with that, you have now learned the basics of programming, awesome!
There is still much to learn however. From conditional statements, loops, all the way to creating your own Functions. Steel offers many more features which would be found in a real programming language.

# Conditional Statements
Conditional statements can be used to only execute code in specific situations. For example, only triggering the abort action group if the altitude is below a threshold.

## if Statement
The if statement takes a bool, a type which indicates either a true or false value, and if the specified bool is true executes code within brackets.

An example of an if statement:
```
if (true)
{
	log("always logs since condition is always true")
}
```

For if statements with only 1 line of instructions like here, we can simply remove the brackets as well like so:
```
if (true)
	log("always logs since condition is always true")
```

Here this code will always execute, since the inputted condition is always true. However, there are many ways to get bools in more practical scenarios.

## Operators
Operators indicate interaction between multiple terms, some operators are used for math operations(for example `+` with 2 numbers) but the ones we are looking for are bool operators.

The primary operators you will be using are equality operators. These indicate whether or not terms are the same, or their relationship to each other. 

For example, using the `==` operator, you can check whether 2 terms are equal(true if they are, false if they aren't), Or using `!=` you can check if they are not equal. 
For numbers, you can also use `<` to indicate lesser(true if the left term is lesser than the right), `>` to indicate the opposite. `<=` and `>=` also represent less than and greater than equal to respectively.

Bool operators will also be commonly used. Bool operators allow you to setup conditions, so for example 2 bools needing to be true at once to satisfy a condition.
`&&` represents an `and` operator, which means the term to the left and the term to the right both have to be true in order for it to be true. 
`||` represents an `or` operator, which means either the left or right term have to be true in order for it to be true.

Here is an example of using bool operators:
```
if (true && false)
	log("This will never log, since both the first and second condition must be satisfied")

if (true || false)
	log("This will always log though, since only one of these conditions needs to be satisfied")
```

You can also get the opposite of a bool's current state using `!`, so if a bool is true `!` will make it false, and if its false it will be made true.

Here is an example of that:
```
bool yes = true
if (!yes)
	log("This will never log, since the ! is making the condition false")
```

## Using Equality Operators
Lets use our new knowledge of `if` statements and operators together to write a small script, this script will set the throttle on the vessel to full once the ground is within a certain distance.

First we will want our imports, we need to access the vessel so the `vessel` library will do. Computing is also an important library since it gives us access to the computers logs and functions to display info to the screen, so we should import it too, like so:
```
import computing
import vessel
```

The vessel is stored in a global term, similar to the kerbnet, called `VESSEL`. We want to make a check to see if the vessel is within some threshold, lets say 150 meters, of the ground. In order to do this we will use our previously mentioned less then or equal to operator.
Like so:
```
if (VESSEL.ground_dist <= 150.0)
{
}
```
This will, whenever we are within 150 meters, execute the instructions within the brackets. 
This works because all `term`s in Steel have a series of supported equality operators. `number`s in steel, such as these floats, support operators such as greater or less then. 
When we request a comparison operation we are effectively asking the term to the left of the operator, or `VESSEL.ground_dist` in this case, to compare itself to the right term. It than returns with a bool indicating whether or not they match in the requested way, in this case if they are less than or equal to 150.

With that out of the way, lets set the vessel throttle to full. The throttle on a vessel goes on a 0 to 1 scale, so we can just set it to 1 for full.
We have done most everything in this area already, with the only exception being setting a field. Setting a field is pretty much the same as setting a term, except instead of setting the entire value of the term, you are setting a specific part of the term. 
```
if (VESSEL.ground_dist <= 150.0)
{
	display("burn has started!")
	VESSEL.throttle = 1
}
```

With that, now the script will apply full throttle to the vessel when within 150.0 meters. However, this will always burn at 150 meters, regardless of where our vessel is actually moving. So lets add in a check to prevent it from throttling above a certain speed.

## Using Bool Operators
Lets add a condition to our if statement, so that we only ever burn if we are within 150 meters of the ground AND have a vertical speed of 40 m/s.

to do this, we add an And operator, so `&&`, then place our second condition after it. Our second condition will be like before, using an equality operator to make sure we are moving faster than 40 m/s. Keep in mind, vertical_speed's value will be negative if we are going down, and we will likely want to check if we are going down past 40 meters a second, not up. So we will use a less then operator against -40.
Like so:
```
if (VESSEL.ground_dist <= 150.0 && VESSEL.vertical_speed <= -40)
{
	display("burn has started!")
	VESSEL.throttle = 1
}
```

Now, what exactly is happening here? Well, each condition will be searched through one by one. 
First we will see if the ground distance is within 150 meters, if it isn't the condition is false and the contents within the `if` statement won't execute. 
If its true, we will move onto the condition to the right side of the `&&` and then we will only execute if that condition is true as well. 
This can be applied to an unlimited number of And statements(within reason), as Steel will keep moving to the right until all conditions are satisfied.

However, this script has a flaw. It only includes vertical speed. If we are moving at a horizontal speed of 40 meters a second, it will do nothing. We can remedy this using our other bool operator, Or(`||`).
Using an Or operator, we can make it execute if we are moving 40 meters a second vertically OR moving 40 meters a second horizontally, like so:
```
if (VESSEL.ground_dist <= 150.0 && VESSEL.vertical_speed <= -40 || VESSEL.horizontal_speed <= -40)
{
	display("burn has started!")
	VESSEL.throttle = 1
}
```

This works mostly the same as before, with the only different being either vertical speed or horizontal speed being over 40 satisfying the first And condition.

## If Branches
Lets add a little more to our script, now we want to burn at half throttle if we are within 500 meters but not within 150. How do we do this? We can add a new `elif` statement below the body of the `if` statement to create an If Branch.

If Branches are structured like a tree. You have the first `if` statement which acts as the root, this will always be checked first. Then you have `elif` statements after it acting as branches of the tree, if the `if` statement's condition is false it will move onto the next `elif` statement and check its condition. If its false, it will move onto the next one, and so on until it either finds a condition that is true or it reaches the end of the tree. 

Now, lets add our `elif`. The syntax for it is the same, except it uses `elif` instead of `if`. Because of this, it can just be the same as before except it compares against 500 instead of 150.
Like so:
```
if (VESSEL.ground_dist <= 150.0 && VESSEL.vertical_speed <= -40 || VESSEL.horizontal_speed <= -40)
{
	display("burn has started!")
	VESSEL.throttle = 1
}
elif (VESSEL.ground_dist <= 500.0 && VESSEL.vertical_speed <= -40 || VESSEL.horizontal_speed <= -40)
{
	display("light burn has started!")
	VESSEL.throttle = 0.5
}
```
This works for what we are trying to do because if the first `if` is true, then the `elif` won't ever execute. But if its false, it will then move onto the `elif`, and if the `elif`'s condition is true it will execute its code.

For utility, lets also make it to where if none of these conditions are true we display a message stating that it hasn't begun to burn yet. That way we know its executing.
This can be done with an `else` statement at the end of an If Branch. `else` statements execute if all other conditions in an If Branch are false, as a result of this they act as the end to an If Branch and should always be placed there. 
You can use them like so:
```
if (VESSEL.ground_dist <= 150.0 && VESSEL.vertical_speed <= -40 || VESSEL.horizontal_speed <= -40)
{
	display("burn has started!")
	VESSEL.throttle = 1
}
elif (VESSEL.ground_dist <= 500.0 && VESSEL.vertical_speed <= -40 || VESSEL.horizontal_speed <= -40)
{
	display("light burn has started!")
	VESSEL.throttle = 0.5
}
else
{
	display("not burning yet")
}
```
Now whenever the first `if` and second `elif` statements have false conditions the last `else` branch will execute, displaying the message. 

## Finale
And with that you should now have an understanding of If statements and branches, giving you an idea of one of the most fundamental concepts in programming. With these ideas alone you can create capable and complex systems.

# Loops
Loops in steel allow you to continuously repeat a series of actions for as long as a condition is met. An example of a loop would be enumerating over all of the parts on a vessel, this will repeat a series of code for each item in the collection until there are no more items left.

So lets do exactly that, lets for each part on the vessel first check if the part is a solar panel, if it is extend it. If it isn't, move onto the next part.

## Enumerable
An `Enumerable` is a type which represents a collection of terms which can be iterated over. An example of an Enumerable would be a `List<T>`, which stores a list which you can add terms to and remove from. You can iterate over the items in an `Enumerable` using a `foreach` statement.

## foreach Statement
The `foreach` allows you to iterate over an Enumerable, or collection of terms. In order to use a `foreach` statement you first need to in parentheses state the type you want to get from the `Enumerable`, the name of the term the current item will be stored in, and than the name of the `Enumerable` to iterate over.
Like so:
```
foreach (Part part in VESSEL.get_parts())
{
	log(part.name)
}
```

This works by going through one by one every part on the vessel, each part being assigned to the `part` term declared in the `foreach` statement, and then logging that parts name. Than once it has been logged, moving onto the next part and doing it over again. It will keep doing this until this has been done for all parts on the vessel.

## Using foreach
Now, lets use the `foreach` for our use case. First we will want to import `computing` & `vessel` in order to get access to vessel functions. 
Like so:
```
import computing
import vessel
```

Now lets enumerate over our vessel's parts like we did before, like so:
```
foreach (Part part in VESSEL.get_parts())
{

}
```
Now, we only want to get parts which have a solar panel module. But how do we do that? The answer is loop keywords. Loop keywords allow you to modify the execution of the current loop. 
In our case we would want `continue` since it will skip the current loop and move to the next one. Meaning it will move to the next part on the vessel.
`break` is another looped keyword, which stops the loop all together.

To use our `continue` keyword, we will need to check to see if the current part does not have a "Deployable Solar Panel" module, which is used by solar panels which can be extended. Then if it doesn't, we `continue`.
Like so:
```
foreach (Part part in VESSEL.get_parts())
{
	if (!has_module("Deployable Solar Panel"))
		continue
}
```

Now we are skipping over any part which isn't a solar panel, all thats left to do is extend the solar panel. Which we can do using the Solar Panels actions, specifically the "Extend Solar Panel" action.
This is fairly simple to do, we just call the `activate_action` Function on the part with the name of the action and pass the name of the action to it, like so:
```
foreach (Part part in VESSEL.get_parts())
{
	if (!part.has_module("Deployable Solar Panel"))
		continue
	part.activate_action("Extend Solar Panel")
}
```