# Fundamental Principles

- think very precisely about how you solve a problem
- break the problem down into steps for the a computer to execute
- test your work as early and as thoroughly as possible
- express your thoughts as code

# REPL - Read Evaluate Print Loop
- a scratch pad for programming

- Android : Termux
- iOS : Termius -> SSH to nodeJS server
- Desktop : Terminal

## Data
- Primitives
    - Numbers
        - 1(integer), 0.5(float)
    - Strings (text)
        - "abc"
    - Boolean
        true/false
- Reference Types
    - Objects
        - {some:"data"}
    - Arrays
        - [1,2,3,4,5,6,7,8,9,10]

## Computation
- Expressions
    - 1 + 1
    - rightNow + SevenHours
- Functions
    - (x)=>x*x //square function
    - (x, y)=> x + y //simple addition function
- Dataflow
    - fp.flow()

## Storing and Manipulating Data

    var bundleOfLeaves = 30
    var tree = {trunk:7, leaves: bundleOfLeaves}
    var forest = [tree, tree, tree]
    
    var buildTree = (trunkSize, leafCount) => { 
                        return {trunk: trunkSize, leaves: leafCount} 
                    }
   
    var buildForest = (treeCount) => { 
                          var treePlaceHolders = _.range(1,treeCount);
                          return _.map(treePlaceHolders, (placeHolder) => { 
                                          return buildTree(placeHolder*6, placeHolder*40)
                                       }) 
                       }

# Exercises
1. Write a program that prints ‘Hello World’ to the screen.
2. Write a program that asks the user for their name and greets them with their name.
    1. Modify the previous program such that only the users Alice and Bob are greeted with their names.
3. Write a program that asks the user for a number n and prints the sum of the numbers 1 to n
    1. Modify the previous program such that only multiples of three or five are considered in the sum, e.g. 3, 5, 6, 9, 10, 12, 15 for n=17
4. Write a program that prints a multiplication table for numbers up to 12.
5. Write a guessing game where the user has to guess a secret number. After every guess the program tells the user whether their number was too large or too small. At the end the number of tries needed should be printed. It counts only as one try if they input the same number multiple times consecutively.

# Challenge - Simon Says v.0.0.1

- store 3 levels of Simon Says in an array
- Simon will ask us to repeat 4 letters in a particular sequence
- call a function that displays the first series
- call a function that tests simons command with our response
- call a function that displays the second series
- call a function that tests simons command with our response
- call a function that displays the third series
- call a function that tests simons command with our response

# Additional Study
https://www.khanacademy.org/computing/computer-programming/programming
