Welcome to the lnx language!

lnx is an interpreted language with parser implemented in C++. It's aim is to be simple, and easy to write (hopefully also easy to read ;) ), and not optimized for efficiency (that'll come later maybe).

I included folder with examples, so it should be easier to start.

Functionality of the language is very limited for now, because I just started working on it, and it's my first language ;)

Here's an example of calculating fibonacci numbers with it:

    1 #!/usr/bin/lnx
    2 
    3 var a: Int = 0
    4 var b: Int = 1
    5 var c: Int
    6 
    7 print "$(a) $(b) "
    8 
    9 loop 20
   10     c = a + b
   11     print "$(c) "
   12     a = b
   13     b = c
   14 end loop
   15 
   16 println

Oh, and one more thing... It's just a hobby, won’t be big and professional like python ;)

