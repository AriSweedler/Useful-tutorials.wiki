# The Guide-o-graph model
This is a philosophy that helps you determine if you should keep reading a guide, and who you can recommend it to.

The guide-o-graph can be thought of as a 2D plot. The axes are:
1. "`Tutorial` to `reference`" (Is this not enough information? Is this too confusing?)
1. "`Beginner` to `advanced`" (Do you already know this stuff? Do you not know stuff they assume you do?)

## Tutorial vs. Reference
There's a big difference between these two! Tutorials will teach you what things are (and how to use their basic capabilities), whereas reference guides will have an immense - and specific - amount of information. Start with tutorials to learn something so you're taught what's important and what's not! And refer to references, because they'll tend to be better organized and more useful/in-depth.

In the following example, we'll pretend that you want to use a linked list in a java program. You might want to start with a tutorial on linked lists (or java). Or, you might just go straight to the Java Docs reference on linked lists.

### Tutorial
If you don't know what a linked list is, then understand this: It's a data structure that allows for easy insertion and deletion in the middle of the data. Boom, basic tutorial over.

More in-depth tutorial: Linked lists are sequential access, (so good luck finding the 150th entry quickly). In the parenthesis to the left you see commentary that's common in tutorial-style stuff, but not in reference-style stuff. Here's a [visual representation of a linked list](https://i.pinimg.com/736x/42/84/fe/4284fe7c30ada947ce40b59f153af1fd--linked-list-data-structures.jpg). If you don't know how to USE a linked list, read [this](https://www.codementor.io/codementorteam/a-comprehensive-guide-to-implementation-of-singly-linked-list-using-c_plus_plus-ondlm5azr).

### Reference
Once you know what a linked list is, and how to code in Java, the only thing stopping you from making a neat program that takes advantage of Java's built-in linked list capabilities is the syntax. Well, luckily you can look that up at the handy [Java Docs](https://docs.oracle.com/javase/7/docs/api/java/util/LinkedList.html). It's exactly what you want - a ton of information that you can sift through really easily. You might notice that JavaDocs also contains documentation on the many many many other built-in capabilities, but since I linked you directly to the page for linked lists you didn't have to worry about any of that getting in your way.

## Beginner vs. Advanced
This one isn't as large of a difference, and it's much more straightforward. Sometimes, a guide will be too complicated to read. That's okay. Set it down, table it for later. Slogging through big words WILL teach you a lot, but you might be waaaay better off simply finding a simpler guide, getting a solid grasp of the basics, and THEN moving on. Going back to the linked lists example...

### Beginner
Computers organize data so it's quick and easy to access. One such organization is an "Array". Arrays put stuff in memory in physically adjacent blocks. This makes it easy to run through a list and look at each item. Or, it makes it easy to find the 15th item in a list (supposing you know the start point). However, to insert something at the beginning of an array, you must shift EVERYthing else over one space to the right. That's needlessly slow!

Another way to organize data (Computer Scientists call ways to organize data "Data Structures", and that's what we'll do as well, from now on) is the "linked list". A linked list is great because you can quickly and easily insert something into a linked list. However, to look at a random piece of data in a linked list, you need to start from the beginning and keep looking at the next entry until you finally get to the object that you want.

### Advanced
Try understanding multivariable calculus without understanding single-variable calculus. It's possible, but a lot harder. This concept can be extrapolated to everything – especially computers! Computers are 1000 simple layers stacked on top of each other. If you want to understand `b`, make sure you know what the heck `a` is first.

An advanced guide will assume a lot of knowledge. If you have that knowledge, then good. If you DON'T have that knowledge, then the [reading stack](https://github.com/AriSweedler/Useful-tutorials/wiki/reading-stack) is your friend. But still, you don't want to read *too* advanced of a guide – you'll be spending too much effort on understanding something that would be easier to understand if only it was presented to you in better terms.

## Conclusion

Guides can only cater to so many people. If you realize that a guide doesn't properly cater to you, don't keep investing time into it! Find a guide that more suits your skill level, so you can optimally learn.