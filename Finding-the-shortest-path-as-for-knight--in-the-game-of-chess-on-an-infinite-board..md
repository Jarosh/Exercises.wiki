> The knight is the piece in the game of chess that, in one turn, can move two squares horizontally and one square vertically or two squares vertically and one square horizontally.

> An infinite chessboard is given. All of its squares are empty except for the square with coordinates  (0,0), where a knight stands.

> Write a function:

> `def solution(A, B)`

> that, given two numbers A and B, returns the minimum number of turns required for the knight to move from square (0,0) to square (A,B). The function should return -1 if the knight cannot reach the given square. The function should return  -2 if the required number of turns exceeds 100,000,000.

> For example, given A=4 and B=5 the function should return 3, because the knight requires three turns to move from square (0,0) to square (4,5):

> * in the first turn the knight moves from square (0,0) to square (2,1);
> * in the second turn the knight moves from square (2,1) to square (3,3);
> * in the thirs turn the knight moves from square (3,3) to square (4,5)

> Assume that:
> * A and B are integers within the range [-100,000,000...100,000,000]

> Complexity:
> * expected worst-case time complexity is O(1);
> * expected worst-case space complexity is O(1).


***

Ok, here we are... people with no math background but with a need to pass another test :) Fortunately, such kind of tests could be visualized on paper and then all the obvious patterns could be extracted and converted to the code literally by guess.

First of all, don't get yourself caught. The task is not that much about calculating the minimal number of steps to a destination point, but more about figuring out whether that specific point could be reached out at all. And that's where I'll begin from.

Imagine two ultimate cases when you're taking same moves all way long, i.e. either moving two squares horizontally and one square vertically over and over again into infinity, or moving two squares vertically and one square horizontally into infinity as well. For better visualization let's do some paperwork:

![](https://github.com/Jarosh/Exercises/blob/master/path-of-chess-knight/path-of-chess-knight-01.png?raw=true)

As you may have guessed black boxes stay for abovementioned two ultimate pathes with dark dots for reachable points along them. Those two pathes are showing us a sort of boundaries, there're obviously no points that could be reached out with given moving rules outside of in between those in that quadrant (until otherwise specified whatever is described below is so far about that quadrant I where X and Y are both positive), and here's how one may describe every point inside (inclusively) those boundaries in terms of ratios of X to Y:

> ( x/y >= 0.5 && x/y <= 2 ) 

where 0.5 and 2 are ratios of X to Y describing our boundaries in between of those potentially reachable out points may be met. Yes, that's that nasty word - 'potentially', because not every point that's inside could be reached out as well.

![](https://github.com/Jarosh/Exercises/blob/master/path-of-chess-knight/path-of-chess-knight-02.png?raw=true)

If you have developed visualization skills, you may check what those orange dots stay for, If you don't then just take my word for it: those are for reachable points in between the boundaries. As you may see sequences of those orange dots are forming a sort of diagonals between 'opposite' reachable points (dark dots) along the boundaries. By 'opposite' in this case I mean points with swapped X and Y, e.g. (8,16) is an opposite of the (16,8) So, how could those 'diagonals' formed by orange dots described then? Easily enough: +1 on X-axis and -1 on Y-axis... until opposite reachable point along the boundary is reached out. Just think of it as:
- 8;16
- 9;15
- 10;14
- 11;13
- 12;12
- 13;11
- 14;10
- 15;9
- 16;8

Have you guessed pattern yet? As for this specific 'diagonal', the sum of X and Y of every reachable point on it will be the same, but our interest not in the sum as such, but in the fact that the sum is divided by 3, hence we may extend out reachebility checking expression with the following:
> ( (x+y) % 3 == 0 )

***

**JavaScript** 

```javascript
function solution(A, B) {
    return ( x/y >= 0.5 && x/y <= 2 && ( (x+y) % 3 == 0 ) )
        ? 123
        : -1;
}
```