I'll just use this to keep notes on my experiences/thoughts while doing AoC 2018. ~~I should probalby move this to markdown!~~ _Done!_

## Day 4
**Part 1:** To begin, I slightly pre-processed my input data by sorting it in Google sheets 😈 Moving on to the main problem, I was excited to use collections of collections! Give me a ```map<int, map<int, int> >``` (it can be maps all the way down) and I can solve anything, yo.

**Part 2:** Minor reuse of Part 1.

## Day 3
**Part 1:** Got some structure input data this time - time to parse it, parse it good.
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

**Part 2:** Ended up being pretty straight forward: fill in the cloth by accumulating claims and then walk over the claims again looking for the one that had no overlap.

## Day 2
**Part 1:** I was somewhat inundated by the various ways C++ allows me to iterate over a STL collection (in this case, a map): basic iterator, C++11 [range-based for loop](https://en.cppreference.com/w/cpp/language/range-for), for_each w/ lambda. I went with the second option, but will explore the for_each later, I think.

**Part 2:** I feel kind of dirty for my O(n<sup>2</sup>) solution, though performance isn't technically a requirement/problem with this project 😅 Also, I was lazy with the final solution. Rather than programmatically determining the single character discrepancy, I just printed them out and visually inspected the two strings to get the final answer. I think my laziness and lack of efficiency & elegance is making Donna nuts!

## Day 1
Easy enough, really just about making sure I can write and run C++ and read data from a file.

For part 2, I simply wanted to use a hashtable. The STL map seems like the obvious choice, though seems klunky in practice. I'll assume that's because it's C++ :P 

**Update**: looks like the STL map is typically implemented as a BST, whereas the [unordered_map](http://www.cplusplus.com/reference/unordered_map/unordered_map/) is typically a hashtable.

I need to refactor how I structure my daily projects. Rather than separate folders for part-1 and part-2, I want a single src folder. I'll need to refactor the Makefile to build the two separate binaries (or possibly use a single program, though that likely won't work well because the part-2 solution often involves modifying the part-1).

Also, I'm doing this all in vim to try and exercise those muscles a bit. 