I'll just use this to keep notes on my experiences/thoughts while doing AoC 2018. ~~I should probably move this to markdown!~~ _Done!_

## [Day 15](https://adventofcode.com/2018/day/15)
**[Part 1](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-15/part-1.cpp):** Wow, this was a bit of a beast for Day 15! Another simulation, though this time there was also the added complexity of finding shortest paths. I initially jumped straight into a [depth-first search implementation](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-15/part-1-vector.cpp), which took a while to get correct (thanks to [Cyn](http://www.cynthiawessling.com/) for discussing it with me - I appreciate the input of a good PM!). However, the downside to the DFS is that it's O(4<sup>n</sup>), meaning I could run the samples in a few minutes, but the full problem was going to take a while (a few days, if not more).

After realizing this, I switched to a breadth-first approach. I was able to pretty quickly refactor (and simplify) my code. However, when I ran the samples, I was a little bit off! Turns out, I wasn't following the combat rules exactly as specified. It pays to read the requirements carefully, kids. Anyway, after fixing that, I was finally able to get the right answer. Also, here's a quick animation of my final solution in action:

![](https://github.com/jeffphi/advent-of-code-2018/blob/master/media/day-15-part-1.gif)

**[Part 2](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-15/part-2.cpp):** I figured this part would be pretty straightforward after getting past Part 1. However! When running the five sample inputs, the first two were correct, but for the third and fourth my number of rounds were both under by one. Further, on the fifth example, my number of rounds was over by one! I ran my full puzzle input through and submitted the result: too high. I tried resubmitting with the umber of rounds reduced by one: too low! 

Ugh, I'm tired of this puzzle, moving on for now.

## [Day 14](https://adventofcode.com/2018/day/14)
**[Part 1](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-14/part-1.cpp):** Straightforward.

**[Part 2](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-14/part-2.cpp):** Straightforward.

_**Bonus trivia**_: _December 14<sup>th</sup> is my birthday!_

## [Day 13](https://adventofcode.com/2018/day/13)
**[Part 1](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-13/part-1.cpp):** Conceptually, not a difficult problem. In practice, I found it to be fairly fiddly, though printing out the state was a good way to confirm that things were on the right track (or not). In fact, if I have the time (which I won't) it'd be fun to go back and properly animate the mine carts! 

One particular snag I hit was the awkwardness in C++ to pass 2D arrays around. I initially wanted to used a ```cart[rows][cols]``` but switched to a ```vector< vector<cart> >```. I also found it tricky consistently making sure I was dealing with a reference to my data vs. a copy 😜

**[Part 2](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-13/part-2.cpp):** Not too bad, just hacked together a way to keep track of a cart's location and how many were still alive.

## [Day 12](https://adventofcode.com/2018/day/12)
**[Part 1](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-12/part-1.cpp):** Ah, the good ol' [Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life). Pretty straightforward. One potentially tricky part would be to properly handle the edge cases where plants approach the end of the buffer. However, since I knew the number of generations, I simply added sufficient buffer to ensure I could reference a couple of legit locations before or after the cell in question.

_**Bonus trivia**_: _I happen to own a copy of the Scientific American magazine where Conway's Game of Life first appeared. From the Wikipedia: The game made its first public appearance in the October 1970 issue of Scientific American, in [Martin Gardner](https://en.wikipedia.org/wiki/Martin_Gardner)'s "[Mathematical Games](https://en.wikipedia.org/wiki/Mathematical_Games_(column))" column._

**[Part 2](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-12/part-2.cpp):** Yes, it would take a long time to actually run though all 50 billion generations 😄 Luckily, the pattern became fixed pretty soon. The mildly tricky part was that it kept progressing to the right. However, this just represented a fixed increase per generation, so simple extrapolation did the trick. Also, I was happy that the Mac calculator app was designed to work with numbers in excess of 26 trillion 😅

## [Day 11](https://adventofcode.com/2018/day/11)
**[Part 1](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-11/part-1.cpp):** Straightforward.

**[Part 2](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-11/part-1.cpp):** Relatively straightforward, but required a fair amount of fiddling since I was a little too fast & loose with my coding 😜

## [Day 10](https://adventofcode.com/2018/day/10)
**[Part 1](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-10/part-1.cpp):** Man, I struggled on this one a bit since I was limiting myself entirely to the console. I ended up using [ncurses](https://en.wikipedia.org/wiki/Ncurses) to animate my stars (I've actually been looking for an excuse to play around with ncurses!). The resolution was pretty poor, but I could see where the stars were eventually coming together.  

_**Bonus trivia**_: _I happen to know [Pavel Curtis](https://en.wikipedia.org/wiki/Pavel_Curtis), the guy who wrote the original [pcurses](https://invisible-island.net/ncurses/license-mail/original-ncurses.faq.html). Go and buy some of his [puzzles](http://www.pavelspuzzles.com/)!_

![](https://github.com/jeffphi/advent-of-code-2018/blob/master/media/day-10-part-1.gif)

So, I dumped the data around that point in time until I zeroed in on the exact moment and then plotted it in Google Sheets to read the (flipped) answer.

![](https://github.com/jeffphi/advent-of-code-2018/blob/master/media/day-10-spreadsheet.png)

**Part 2**: Already had the answer from doing Part 1 (I was keeping track of the time).

## [Day 9](https://adventofcode.com/2018/day/9)
**[Part 1](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-09/part-1.cpp):** **Update**: Turns out my wrapping / modulo code was wrong! The fine folks hanging out on the [Advent of Code subreddit](https://www.reddit.com/r/adventofcode/) pointed out the error of my ways [(discussion link)](https://www.reddit.com/r/adventofcode/comments/a4xwcz/day_9_part_1_slightly_off/) 😅 

***

Yikes, I'm stuck! I'm just using an STL vector, which (inefficiently) does what I need. However! When I run against the sample input, my results are all slightly off. I need a code review...

```
10 players, 1618 marbles. Expect 8317,   got 8315
13 players, 7999 marbles. Expect 146373, got 146343
17 players, 1104 marbles. Expect 2764,   got 2779
21 players, 6111 marbles. Expect 54718,  got 54717
30 players, 5807 marbles. Expect 37305,  got 37304
My input: 416 players; last marble is worth 71617 points. Hi-score: 420166 <-- incorrect!
```
**[Part 2](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-09/part-2.cpp):** Of course, my use of the O(n) vector from part one didn't work for the large input of Part 2. However, my quick and dirty doubly linked list does the trick.

## [Day 8](https://adventofcode.com/2018/day/8)
**[Part 1](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-08/part-1.cpp):** Straightforward.

**[Part 2](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-08/part-2.cpp):** So, I thought it would be straightforward, but I was getting an unexpected segmentation fault. Eventually, I realized that my recursive approach was probalby overflowing the stack (thanks for the cryptic seg fault message, C++ 😛). Turns out on linux/mac you can see (and adjust) your stack size using the handy [ulimit](https://ss64.com/bash/ulimit.html) command! My stack was just a paltry 8MB:

![](https://github.com/jeffphi/advent-of-code-2018/blob/master/media/ulimit-1.png)

So, I naturally bumped it up to the maximum of 65MB and was able to run my program 😈: ```ulimit -S -s 65532```

## [Day 7](https://adventofcode.com/2018/day/7)
**[Part 1](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-07/part-1.cpp):** Again, this problem required some design time. Key points for me were:
1. Leveraging STL sorted collections
1. Making sure I'm properly passing stuff by reference!

**[Part 2](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-07/part-2.cpp):** I came up with an approach pretty quickly, but hit a wrinkle during implementation. For some reason (that I've still not resolved), my map gets corrupted when I'm about to process the final item. I went so far as to use the debugger ([LLDB](https://lldb.llvm.org/tutorial.html), not gdb - more on this later) without much progress. In the end, I made a visualization to help me observe the execution. Based on the state of the program when it crashed, I was a able to extrapolate and get the right answer 😈 

![Watch those worker elves go!](https://github.com/jeffphi/advent-of-code-2018/blob/master/media/day-07-part-2.gif)

## [Day 6](https://adventofcode.com/2018/day/6)
**[Part 1](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-06/part-1.cpp):** This required a bit more design up front. I thought I had it figured out, simply defining a bounding box so that I could avoid calculating the infinite areas. However, I later realized I would need some sort of explicit way to identify and exclude the coordinates with unbounded areas. I suspect there's an elegant computational geometry solution, but it didn't come to me. Instead, I created a huge area, and then looked for an inflection point in the resulting data (the top of the lower half must then be my answer):

```
4330810
3594621
3574846
2823926
180578
135063
123960
123891
116312
97930
91485
85175
79361
69599
69436
69040
66911
62650
52712
45877
42751
34478
20996
15573
<inflection point>
3223 <-- There it is!
3057
2924
2870
2789
2679
2626
2590
2518
2332
2006
1958
1929
1785
1785
1766
1598
1568
1548
1500
1459
1442
1176
1080
1027
794
```

***Random C++ observations*** 

This tripped me up!
```
int column, row, index = 0; // BAD!

int column = 0, row = 0, index = 0; // OK
```
***Random vim observations***

Convenient command to open vim at a particular line (like if you left off a semicolon and the compiler yells at you):

```vim +66 part-2.cpp```

Easily search & replace in a file:

```%s/foo/bar/g```

**[Part 2](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-06/part-2.cpp):** Straightforward.

## [Day 5](https://adventofcode.com/2018/day/5)
**[Part 1](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-05/part-1.cpp):** I was a little stumped at first on how to best approach this. Eventually, I came up with my stack + string scanning approach, which seemed OK if not space optimal. I was also pleased with the approach I used to check for "opposite polarity units".

**[Part 2](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-05/part-2.cpp):** I was surprised to see that C++ made it relatively easy to [remove](http://www.cplusplus.com/reference/algorithm/remove/) items from a thing! I briefly paused when pulling in something from the [algorithm](http://www.cplusplus.com/reference/algorithm/) namespace - is that cheating? I decided "no", because it's a legit part of the language - yay!

## [Day 4](https://adventofcode.com/2018/day/4)
**Part 1:** To begin, I slightly pre-processed my input data by sorting it in Google sheets 😈 Moving on to the main problem, I was excited to use collections of collections! Give me a ```map<int, map<int, int> >``` (it can be maps all the way down) and I can solve anything, yo.

I was strongly tempted to use a bunch of global variables on this one, but Donna grimaced heavily at me. So, I passed in a bunch of parameters to a function instead. On a related note, why does C++ still require forward declaration?! Rather than carve out some function prototypes, I simply ordered the functions as needed in my source file. It's terrible, but I'm a super lazy developer!

**[Part 2](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-04/part-2.cpp):** Minor reuse of Part 1.

## [Day 3](https://adventofcode.com/2018/day/3)
**[Part 1](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-03/part-1.cpp):** Got some structure input data this time - time to parse it, parse it good.
```
#1 @ 555,891: 18x12
#2 @ 941,233: 16x14
#3 @ 652,488: 16x25
...
#1307 @ 771,864: 13x15
#1308 @ 840,963: 14x18
#1309 @ 116,813: 26x21
```
However! C++ doesn't seem to have a built-in tokenizer! I briefly thought of [std::string::substr](http://www.cplusplus.com/reference/string/string/substr/) hacking, but went instead with [Boost's tokenizer](https://theboostcpplibraries.com/boost.tokenizer).

**[Part 2](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-03/part-2.cpp):** Ended up being pretty straightforward: fill in the cloth by accumulating claims and then walk over the claims again looking for the one that had no overlap.

## [Day 2](https://adventofcode.com/2018/day/2)
**[Part 1](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-02/part-1.cpp):** I was somewhat inundated by the various ways C++ allows me to iterate over a STL collection (in this case, a map): basic iterator, C++11 [range-based for loop](https://en.cppreference.com/w/cpp/language/range-for), for_each w/ lambda. I went with the second option, but will explore the for_each later, I think.

**[Part 2](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-02/part-2.cpp):** I feel kind of dirty for my O(n<sup>2</sup>) solution, though performance isn't technically a requirement/problem with this project 😅 Also, I was lazy with the final solution. Rather than programmatically determining the single character discrepancy, I just printed them out and visually inspected the two strings to get the final answer. I think my laziness and lack of efficiency & elegance is making Donna nuts!

## [Day 1](https://adventofcode.com/2018/day/1)
[Part 1](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-01/src/main.cpp) was easy enough, really just about making sure I can write and run C++ and read data from a file.

For [Part 2](https://github.com/jeffphi/advent-of-code-2018/blob/master/jeff/day-01.2/src/main.cpp), I simply wanted to use a hashtable. The STL map seems like the obvious choice, though seems klunky in practice. I'll assume that's because it's C++ :P 

**Update**: looks like the STL map is typically implemented as a BST, whereas the [unordered_map](http://www.cplusplus.com/reference/unordered_map/unordered_map/) is typically a hashtable.

I need to refactor how I structure my daily projects. Rather than separate folders for part-1 and part-2, I want a single src folder. I'll need to refactor the Makefile to build the two separate binaries (or possibly use a single program, though that likely won't work well because the part-2 solution often involves modifying the part-1).

Also, I'm doing this all in vim to try and exercise those muscles a bit. 