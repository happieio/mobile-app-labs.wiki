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
                                          return buildTree(v*6, v*40)
                                       }) 
                       }

# Exercises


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

