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
Running the script is even simpler then that, you just click the button next to "Execution:" so that its enabled in the parts right click menu. Your log should now be flooding with hello worlds(might want to turn the computer off after a short bit)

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

### Finale
And with that, you have now learned the basics of programming, awesome!
There is still much to learn however, from conditional statements, loops, all the way to creating your own Functions, Steel offers many features which would be found in a real programming language. 