I'll just use this to keep notes on my experiences/thoughts while doing AoC 2018. ~~I should probalby move this to markdown!~~ _Done!_

## Day 1
Easy enough, really just about making sure I can write and run C++ and read data from a file.

For part 2, I simply wanted to use a hashtable. The STL map seems like the obvious choice, though seems klunky in practice. I'll assume that's because it's C++ :P 

**Update**: looks like the STL map is typically implemented as a BST, whereas the [unordered_map](http://www.cplusplus.com/reference/unordered_map/unordered_map/) is typically a hashtable.

I need to refactor how I structure my daily projects. Rather than separate folders for part-1 and part-2, I want a single src folder. I'll need to refactor the Makefile to build the two separate binaries (or possibly use a single program, though that likely won't work well because the part-2 solution often involves modifying the part-1).

Also, I'm doing this all in vim to try and exercise those muscles a bit. 