
# Learning Problem:
* Task T: Playing Checkers
* Performance Measure: P: percente of games won against opponents
* Training experience E: playing pratice games against itself

# Design of the learning system
### We must choose:
1. The Exact **type of knowledge** to be learned
2. A **Representation **of this target knowledge
3. A **learning mechanism**

## Target Function
The "Target Knowledge" we need to achieve is "At a given Board State, we have to choose the best move amongst the legal moves".
This can be implemented as a computer program, or more simply as a function (The Target Function)

### Ideal:
ChooseMove $\[ B \rightarrow M \]$

The target function "ChooseMove" accepts a Board State "B", and among the legal moves from B, it returns the best move "M" to execute.

### Alternative:
V: $\[ B \rightarrow \mathbb{R} \]$

The target function "V" accepts a Board State "B", and returns a score associated to it. The score is any real number.
Once we have learned "V", we can select a move this way:
For each possible move from B, evaluate V with b, which is the Board State resulting from the move. Select the move that will give the highest score V(b).

# Defining V(b)
1. if b is a final board state that is won, then V(b) = 100
2. if b is a final board state that is lost, then V(b) = -100
3. if b is a final board state that is a draw, then V(b) = 0
4. Otherwise, V(b) = V(b'), where b' is the best final board state that can be acheived starting from b and playing optimally until the end.

The point 4 above leads to a _nonoperation _solution - We can't compute that.

# Representation of the Target function
The V Target function above is an ideal target function.
We must find an _approximation function_ that will we call $\hat{V}$.

The following simple representation is suggested:

$$\hat{V}(b) = w_{0} + w_{1}x_{1},  + w_{2}x_{2} + w_{3}x_{3} + w_{4}x_{4} + w_{5}x_{5} + w_{6}x_{6}$$

Where:

* x_{1} is the number of black pieces on the board
* x_{2} is the number of red pieces on the board
* x_{3} is the number of black Knights on the board
* x_{4} is the number of red Knights on the board
* x_{5} is the number of black pieces threatened on the board
* x_{6} is the number of red pieces threatened on the board
* w_{0} to w_{6} are the numerical coefficient (or weights) to be chosen by the learning algorithm. 

# Approximation function: choosing an algo
We need a set of _training examples_
Each training example is a set of a "Board State" and a Score: {b, V_{train](b)}

The sets are easy for "Board States" that are at the end of the game, but scores can be ambiguous for intermediate board states.

We will use the following estimation:

$$V_{train}(b) \leftarrow \hat{V}(Successor(b)$$

## Adjusting the weights
We need to adjust the weights such that we minize the square error between the training values and the predicted ones.

One common implementation of this is the **Least Mean Squared** (LMS) training rule.

$$w_{i} \leftarrow w_{i} + n(V_{train}(b) - \hat{V}(b))x_{i}$$
