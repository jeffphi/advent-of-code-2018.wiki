I'll just use this to keep notes on my experiences/thoughts while doing AoC 2018. ~~I should probalby move this to markdown!~~ _Done!_

## Day 2
For part 1, I was somewhat inundated by the various ways C++ allows me to iterate over a STL collection (in this case, a map): basic iterator, C++11 [range-based for loop](https://en.cppreference.com/w/cpp/language/range-for), for_each w/ lambda. I went with the second option, but will explore the for_each later, I think.

For part 2, I feel kind of dirty for my O(n<sup>2</sup>) solution, though performance isn't technically a requirement/problem with this project 😅 Also, I was lazy with the final solution. Rather than programmatically determining the single character discrepancy, I just printed them out and visually inspected the two strings to get the final answer. I think my laziness and lack of efficiency & elegance is making Donna nuts!

## Day 1
Easy enough, really just about making sure I can write and run C++ and read data from a file.

For part 2, I simply wanted to use a hashtable. The STL map seems like the obvious choice, though seems klunky in practice. I'll assume that's because it's C++ :P 

**Update**: looks like the STL map is typically implemented as a BST, whereas the [unordered_map](http://www.cplusplus.com/reference/unordered_map/unordered_map/) is typically a hashtable.

I need to refactor how I structure my daily projects. Rather than separate folders for part-1 and part-2, I want a single src folder. I'll need to refactor the Makefile to build the two separate binaries (or possibly use a single program, though that likely won't work well because the part-2 solution often involves modifying the part-1).

Also, I'm doing this all in vim to try and exercise those muscles a bit. 