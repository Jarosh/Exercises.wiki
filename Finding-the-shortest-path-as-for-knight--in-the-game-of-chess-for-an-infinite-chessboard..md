_The knight is the piece in the game of chess that, in one turn, can move two squares horizontally and one square vertically or two squares vertically and one square horizontally._

_An infinite chessboard is given. All of its squares are empty except for the square with coordinates  (0,0), where a knight stands._

_Write a function:_

_`def solution(A, B)`_

_that, given two numbers A and B, returns the minimum number of turns required for the knight to move from square (0,0) to square (A,B). The function should return -1 if the knight cannot reach the given square. The function should return  -2 if the required number of turns exceeds 100,000,000._

_For example, given A=4 and B=5 the function should return 3, because the knight requires three turns to move from square (0,0) to square (4,5):_

_* in the first turn the knight moves from square (0,0) to square (2,1);_
_* in the second turn the knight moves from square (2,1) to square (3,3);_
_* in the thirs turn the knight moves from square (3,3) to square (4,5);_

_Assume that:_
_* A and B are integers within the range [-100,000,000...100,000,000]_

_Complexity:_
_* expected worst-case time complexity is O(1);_
_* expected worst-case space complexity is O(1)._


***

Ok, here we are... people with no math background but with a need to pass another test :) Fortunately, such kind of tests could be visualized on paper and then all the obvious patterns could be extracted and converted to the code literally by guess.

First of all, don't get yourself caught. The task is not that much about calculating the minimal number of steps to a destination point, but more about figuring out whether that specific point could be reached out at all.

Let's do some paperwork:

![](https://github.com/Jarosh/Exercises/blob/master/path-of-chess-knight/path-of-chess-knight-01.png?raw=true)

As you may have guessed black boxes stay for two ultimate pathes: as if we've moved exclusively two squares horizontally and one square vertically or two squares vertically and one square horizontally all way long. Those two pathes are showing us a sort of a boundaries, there're obviously no points that could be reached out with given moving rules outside in that quadrant (whatever is described below is so far about that quadrant I where X and Y are both positive until otherwise specified), and here's how one may describe every point inside (inclusively) those boundaries:

> ( x >= 0.5 && x <= 2 ) 

where 0.5 and 2 are ratios of X to Y describing our boundaries in between of those potentially reacheable out points may be met. Yes, that's that nasty word - 'potentially', because not every point that's inside could be reached out as well.

![](https://github.com/Jarosh/Exercises/blob/master/path-of-chess-knight/path-of-chess-knight-02.png?raw=true)

