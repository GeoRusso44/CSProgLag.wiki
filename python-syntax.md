Python has an interesting quirk about it, it does not need semicolons to end lines and also does not use brackets for methods and loops but instead uses indentation to tell the compiler what belongs where. It does this by using end of line to terminate a statement but if you want two statements on the same line you must use a semicolon or if you want to carry over a line to another one you can with "". For example, you can say this in java if(5> 2){ run some command } but in python, it would be if(5>2): run some command

Python has types but it's like JavaScript where the compiler will assign all types at run-time, but just because you don't declare types does not mean they aren't there. If you have a function that wants a string and you give it a list it will error out.

Also interestingly to comment something out you have to use # instead of // like a lot of other languages.

Python can make a lot of assumptions on code, especially with one of its coolest features list and dictionary comprehension. When I started to use it for the assignment I actually got excited over it because going from a low level like C where you need to specify everything and use a linked list and manage memory using list comprehension made it super easy and cut out a large amount of code. Basically what it is doing is making a new list using the old list's data but using conditionals to get specified results back.

A great example I found to show it off while working on the assignment was this: newlist = [expression for item in iterable if condition == True]

https://www.w3schools.com/python/python_lists_comprehension.asp