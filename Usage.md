# How it works

**Axes** is written in Scheme (**Guile**). If you run file _Axes.scm_ you can see prompt in form of colon. Program expects that you will print parameter of the next optical surface or path, for example (T 40), which means that it is a free space with distance 40. Variables are can be used instead of numbers, in this way the result will be symbolical. If you have no more elements in scheme, print empty parentheses. After that program will calculate matrix and print its elements. 

Then you have some choices. First of all it is possible to save result as a file, just print ("file_name") - in parenthesis. If you have a list of variables, you can define part of them (or all) to get simplified result. To do this you have to represent values of the variables as a list, for example ((p 10) (q 20) (r 30)). Also you can start the new session (print "new") or exit the program (print "quit").

Parameters of scheme can be loaded from file also. This way just print the name of the file in parentheses. You can save description of separate elements, such as lens, in different files and thereby create a collection of optical elements.

 