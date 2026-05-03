**Module 7) DA - Introduction to Python**



**Assignment** 



**Q1) What are the types of Applications?**



>An application is a software program designed to perform specific tasks for the user.



Types of Applications

1\. Desktop Applications

Installed and run locally on a computer. (e.g., MS Word, Photoshop)

2\. Web Applications

Run inside a browser over the internet. (e.g., Gmail, YouTube)

3\. Mobile Applications

Designed for smartphones and tablets. (e.g., WhatsApp, Instagram)

4\. Cloud-Based Applications (SaaS)

Hosted on cloud servers, accessed via internet. (e.g., Dropbox, Microsoft 365)

5\. Embedded Applications

Run on specific hardware devices. (e.g., ATM software, Smart TV)

6\. AI / ML Applications

Powered by Artificial Intelligence and Machine Learning. (e.g., ChatGPT, Google Assistant)





**Q2) What is Programming?**



>Programming is the process of giving instructions to a computer to perform specific tasks.



It involves writing code using a programming language

These instructions are called a program or software

Programming solves real-world problems through logic and automation



Examples of tasks done by programming:



Calculating results, storing data, building websites, creating apps





**Q3) What is Python?**



>Python is a high-level, general-purpose programming language known for its simplicity and readability.



Created by Guido van Rossum in 1991

Syntax is similar to plain English, making it beginner-friendly

One of the most popular languages in the world





Key Features:



Simple Syntax – Easy to read and write, like plain English

Interpreted – Executes code line by line

Open Source – Free to download and use

Versatile – Can be used in many different domains

Large Libraries – Supports Pandas, NumPy, Flask, and more





Where is Python Used?



&#x20;Data Analytics – Pandas, NumPy

&#x20;AI \& Machine Learning – TensorFlow, Scikit-learn

&#x20;Web Development – Django, Flask

&#x20;Automation – Scripting, Test





**Q4) Write a Python program to check if a number is positive, negative or**

**zero.**

&#x20;

>code:



*n = int(input("enter the value of number"))*



*if( n > 0):*

&#x20; *print("the number is positive")*

*elif( n < 0):*

&#x20; *print("the number is negative")*

*elif( n == 0):*

&#x20; *print("the number is zero")*



>output:

&#x20;

*enter the value of number 10*

*the number is positive*



**5)Write a Python program to get the Factorial number of given numbers.**



>code



*n = int(input("enter the value for factorial"))*

*fact=1*

*for i in range(1 , n+1 ):*

&#x20;   *fact = fact \* i*

*print(f"the factorial is {fact}")*



>output



*enter the value for factorial 3*

*the factorial is 6*





**6)Write a Python program to get the Fibonacci series of given range.**



>code 



*n = int(input("Enter the range limit for fabonacii: "))*



*a = 0*

*b = 1*



*while a <= n:*

&#x20;   *print(a, end=" ")*

&#x20;   

&#x20;   *a, b = b, a + b*



>output



*Enter the range limit for fabonacii:  5*

*0 1 1 2 3 5* 





**7)How memory is managed in Python?**



>Memory management in Python is the process of \*\*allocating and deallocating memory\*\* automatically during program execution.



1\. Private Heap Memory

All Python objects are stored in a \*\*private heap\*\*. The programmer cannot access it directly — it is fully managed by the \*\*Python Memory Manager\*\*.



2\. Memory Allocation

Python uses \*\*dynamic memory allocation\*\*, meaning memory is assigned to variables and objects at \*\*runtime\*\*, not in advance.



3\. Reference Counting

Python tracks how many times an object is \*\*referenced\*\*. When the reference count reaches \*\*zero\*\*, the memory is immediately freed automatically.



4\. Garbage Collection

Python's \*\*Garbage Collector\*\* automatically removes objects that are no longer in use. It especially handles \*\*circular references\*\* that reference counting alone cannot handle.



5\. Memory Pools (PyMalloc)

Python uses \*\*memory pools\*\* to efficiently manage small objects. Instead of requesting memory from the OS every time, it reuses already allocated memory blocks through \*\*PyMalloc\*\*.



6\. del Keyword

The \*\*del keyword\*\* is used to manually delete a variable or object, which reduces its reference count and eventually frees the memory.



**8)What is the purpose continuing statement in python?**



>  The continue statement is used to skip a particular iteration in a loop without stopping the entire loop, making it useful for filtering or avoiding specific conditions during repetition.





**9) Write python program that swap two number with temp variable**

**and without temp variable.**



**>\[with temp]**

>code 



*x = int(input("enter the number:"))*

*y = int(input("enter the another number:"))*



*print(f"Before swap: x = {x}, y = {y}")*



*temp = x*

*x = y*

*y = temp*



*print(f"After swap:  x = {x}, y = {y}")*



>output



*enter the number: 5*

*enter the another number: 4*

*Before swap: x = 5, y = 4*

*After swap:  x = 4, y = 5*



**>\[without temp]**

>code

*a = 10*

*b = 20*



*print("Before Swap:")*

*print("a =", a)*

*print("b =", b)*



*a = a + b*

*b = a - b*

*a = a - b*



*print("After Swap:")*

*print("a =", a)*

*print("b =", b)*



*>output*



*Before Swap:*

*a = 10*

*b = 20*

*After Swap:*

*a = 20*

*b = 10*

**10) Write a Python program to find whether a given number is even**

**or odd, print out an appropriate message to the user.**



>code



*num = int(input("Enter a number: "))*



*if num % 2 == 0:*

&#x20;   *print(f"{num} is an Even number.")*

*else:*

&#x20;   *print(f"{num} is an Odd number.")*



>output



*Enter a number:  5*

*5 is an Odd number.*



**11) Write a Python program to test whether a passed letter is a vowel**

**or not.**



>code 



*char = input("enter the character :")*



*char + char.lower()*



*if(char == 'a' or char == 'e' or char == 'i' or char == 'o' or char == 'u'):*

&#x20; *print("entered character is vowel")*

*else:*

&#x20; *print("entered character is consonant")*



>output 



*enter the character : d*

*entered character is consonant* 





**12) Write a Python program to sum of three given integers. However, if**

**two values are equal sum will be zero.**



>code 



*n1 = int(input("enter first number:"))*

*n2 = int(input("enter second number:"))*

*n3 = int(input("enter third number:"))*



*if(n1 == n2 or n2 == n3 or n3 == n1):*

&#x20;   *print("zero")*

*else:*

&#x20;   *print(n1 + n2 + n3)*



>output



*enter first number: 5*

*enter second number: 5*

*enter third number: 3*

*zero*





**13) Write a Python program that will return true if the two given**

**integer values are equal or their sum or difference is 5.**



>code



*n1 = int(input("enter first number:"))*

*n2 = int(input("enter second number:"))*



*if(n1 == n2 ):*

&#x20;   *print(True)*

*elif( n1 + n2 == 5):*

&#x20;   *print(True)*

*elif( n1 - n2 == 5):*

&#x20;   *print(True)*

*else:*

&#x20;   *print(False)*



>output



*enter first number: 9*

*enter second number: 4*

*True*



**14)Write a python program to sum of the first n positive integers.**



>code



*n = int(input("enter the number"))*

*sum = 0*

*for i in range(n+1):*

&#x20;       *sum = sum + i*

*print(sum)*



>output



*enter the number 5*

*15*



**15)Write a Python program to calculate the length of a string.**



>code



*name = " welcome to python "*

*len(name)*



>output



*19*



**16) Write a Python program to count the number of characters**

**(character frequency) in a string**



>code



*string = "hello world"*



*for char in string:*

&#x20;   *count = string.count(char)*

&#x20;   *print(char, "->", count)*



>output



*h -> 1*

*e -> 1*

*l -> 3*

*l -> 3*

*o -> 2*

&#x20; *-> 1*

*w -> 1*

*o -> 2*

*r -> 1*

*l -> 3*

*d -> 1*

**17)What are negative indexes and why are they used?**



>In Python, negative indexing means accessing elements of a string, list, or tuple from the end instead of the beginning.



Normal indexing starts from 0 (left to right)

Negative indexing starts from -1 (right to left)



Negative Indexes Used for:



To access elements from the end without knowing the length of the string

To reverse a string or list easily

To slice elements from the end

Avoids the need to calculate len() - 1 to get the last element

Makes code shorter and cleaner



**18)Write a Python program to count occurrences of a substring in a string.**



>code



*name = " welcome to python on demand with sql on python language "*

*substring = "on"*



*result = name.count(substring)*



*print(f"number of occurence are : {result}")*



>output



*number of occurence are : 4*





**19) Write a Python program to count the occurrences of each word in a given sentence** 



>code



*name = "welcome to python on demand with sql on python language"*



*substring = name.split(' ')*



*for word in set(substring):*

&#x20;   *count = substring.count(word)*

&#x20;   *print(f"{word} : {count}")*



>output



*on : 2*

*language : 1*

*to : 1*

*python : 2*

*welcome : 1*

*with : 1*

*sql : 1*

*demand : 1*



**20) Write a Python program to get a single string from two given strings,**

**separated by a space and swap the first two characters of each string.**



>code



*str1 = input("Enter first string: ")*

*str2 = input("Enter second string: ")*



*new\_str1 = str2\[:2] + str1\[2:]*

*new\_str2 = str1\[:2] + str2\[2:]*



*result = new\_str1 + " " + new\_str2*



*print("Original strings:", str1, str2)*

*print("After swapping:", result)*



*>output*



*Enter first string: Hello*

*Enter second string: World*

*Original strings: Hello World*

*After swapping: Wollo Held*





**21) Write a Python program to add 'in' at the end of a given string (length**

**should be at least 3). If the given string already ends with 'ing' then**

**add 'ly' instead if the string length of the given string is less than 3,**

**leave it unchanged.**



>code



*text = input("Enter a string: ")*





*if len(text) < 3:*

&#x20;   *result = text*





*elif text.endswith('ing'):*

&#x20;   *result = text + 'ly'*



*else:*

&#x20;   *result = text + 'in'*



*print(result)*



>output



*Enter a string:  pythoning*

*pythoningly*



**22) Write a Python function to reverses a string if its length is a multiple**

**of 4.**



**>**code

*str1 = input("Enter a string: ")*



*if len(str1) % 4 == 0:*

&#x20;   *result = str1\[::-1]*

&#x20;   *print("Length is multiple of 4 - Reversed String:", result)*

*else:*

&#x20;   *print("Length is not multiple of 4 - Original String:", str1)*



**>**output

*Enter a string:  pranus patel*

*Length is multiple of 4 - Reversed String: letap sunarp*





**23) Write a Python program to get a string made of the first 2 and the last**

**2 chars from a given a string. If the string length is less than 2, return**

**instead of the empty string.**



>code

*str1 = input("Enter a string: ")*



*if len(str1) < 2:*

&#x20;   *print("String length is less than 2 - Empty String returned")*

*else:*

&#x20;   *result = str1\[:2] + str1\[-2:]*

&#x20;   *print("Result:", result)*



**>**output

*Enter a string: Hello*

*Result: Helo*



**24)Write a Python function to insert a string in the middle of a string.**



>code

*name = "welcome to python"*

*length = len(name)*

*print(length)*

*mid = length // 2*



*name\[ :mid] + "machine learning with" + name\[mid : ]*



>output

*17*

*'welcome machine learning withto python'*



**25)What is List? How will you reverse a list?**



A List is a collection of items stored in a single variable. It is ordered, changeable, and allows duplicate values.



Lists are written with square brackets \[ ]

Can store different data types like int, string, float together

Example: list1 = \[1, "Hello", 3.14, True]



>It can be reversed using negative index 



**26)How will you remove last object from a list?**



pop() method removes the last element from the list by default

It can also remove a specific element by passing index — pop(index)



**27)Suppose list1 is \[2, 33, 222, 14, and 25], what is list1 \[-**

**1]?**



>25



**28)Differentiate between append () and extend () methods?**



***append():***



Adds a single element at the end of the list

Adds the element as it is (even a list as one element)



***extend():***



Adds multiple elements at the end of the list

Breaks the iterable and adds each element individually 



**29) Write a Python function to get the largest number, smallest num**

**and sum of all from a list.**



**>**code

*list1 = \[12, 45, 7, 89, 23, 56]*



*largest = max(list1)*

*smallest = min(list1)*

*total = sum(list1)*



*print("List:", list1)*

*print("Largest Number:", largest)*

*print("Smallest Number:", smallest)*

*print("Sum of All:", total)*



>output

*List: \[12, 45, 7, 89, 23, 56]*

*Largest Number: 89*

*Smallest Number: 7*

*Sum of All: 232*



**30)How will you compare two lists?**



== operator → compares two lists element by element

If all elements are equal and in same order → returns True

If elements are different or in different order → returns False



**31) Write a Python program to count the number of strings where the string**

**length is 2 or more and the first and last character are same from a given list**

**of strings.**



**>**code

*list1 = \["aba", "xyz", "aa", "x", "bbb", "abab"]*



*count = 0*

*for s in list1:*

&#x20;   *if len(s) >= 2 and s\[0] == s\[-1]:*

&#x20;       *count += 1*



*print("Count:", count)*


**>**output

*Count: 3*





**32)Write a Python program to remove duplicates from a list.**



>code



*list1 = \[1, 2, 2, 3, 4, 4, 5]*



*list2 = list(set(list1))*



*print("Original List:", list1)*

*print("After Removing Duplicates:", list2)*



**>**output

*Original List: \[1, 2, 2, 3, 4, 4, 5]*

*After Removing Duplicates: \[1, 2, 3, 4, 5]*



**33)Write a Python program to check a list is empty or not.**



**>**code

*list1 = \[]*



*if len(list1) == 0:*

&#x20;   *print("List is Empty")*

*else:*

&#x20;   *print("List is Not Empty")*



**>**output

*List is Empty*



**34) Write a Python function that takes two lists and returns true if they**

**have at least one common member.**



**>**code

*list1 = \[1, 2, 3, 4, 5]*

*list2 = \[4, 6, 7, 8, 9]*



*for i in list1:*

&#x20;   *if i in list2:*

&#x20;       *print("Common member found:", i)*

&#x20;       *break*

*else:*

&#x20;   *print("No common member")*



**>**output

*Common member found: 4*



**35) Write a Python program to generate and print a list of first and last 5**

**elements where the values are square of numbers between 1 and 30.**

**>**code
*squares = \[]*



*for x in range(1, 31):*

&#x20;   *squares.append(x\*\*2)*



*print("First 5 elements:", squares\[:5])*

*print("Last 5 elements:", squares\[-5:])*



*>output*

*First 5 elements: \[1, 4, 9, 16, 25]*

*Last 5 elements: \[676, 729, 784, 841, 900]*



**36) Write a Python function that takes a list and returns a new list with**

**unique elements of the first list.**



**>**code

*list1 = \[1, 2, 2, 3, 4, 4, 5, 5]*



*unique\_list = \[]*

*for i in list1:*

&#x20;   *if i not in unique\_list:*

&#x20;       *unique\_list.append(i)*



*print("Original List:", list1)*

*print("Unique List:", unique\_list)*



*>*output

*Original List: \[1, 2, 2, 3, 4, 4, 5, 5]*

*Unique List: \[1, 2, 3, 4, 5]*





**37)Write a Python program to convert a list of characters into a string.**



**>**code

*list1 = \['P', 'y', 't', 'h', 'o', 'n']*



*result = "".join(list1)*



*print("List:", list1)*

*print("String:", result)*



**>**output

*List: \['P', 'y', 't', 'h', 'o', 'n']*

*String: Python*



**38)Write a Python program to select an item randomly from a list.**



**>**code

*import random*



*list1 = \[10, 20, 30, 40, 50]*



*item = random.choice(list1)*



*print("List:", list1)*

*print("Randomly Selected Item:", item)*



*>*output

*List: \[10, 20, 30, 40, 50]*

*Randomly Selected Item: 30*



**39)Write a Python program to find the second smallest number in a list.**



**>**code

*list1 = \[10, 5, 8, 3, 7, 1]*



*list1.sort()*



*print("List:", list1)*

*print("Second Smallest Number:", list1\[1])*



>output

*List: \[1, 3, 5, 7, 8, 10]*

*Second Smallest Number: 3*



**40)Write a Python program to get unique values from a list** 



>code

*list1 = \[1, 2, 2, 3, 4, 4, 5, 5, 6]*



*unique = list(set(list1))*



*print("Original List:", list1)*

*print("Unique Values:", unique)*



>output

*Original List: \[1, 2, 2, 3, 4, 4, 5, 5, 6]*

*Unique Values: \[1, 2, 3, 4, 5, 6]*



