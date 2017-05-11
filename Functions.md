EasyGen provides few functions to manipulate output.All functions are case sensitive.This functions are :  

### NEW_LINE()
As the name implies, NEW_LINE() inserts a new-line character  

### TAB()
As the name implies, TAB() inserts a **\t** character

### REP( expression , number )  
**parameters :**  
1. _expression_ is any valid EasyGen expression
2. _number_ means how many time, _expression_ will be repeated  
for more information about REP, please visit : [Repetition](https://github.com/mostafa-asg/EasyGen/wiki/Repetition)

### REP( expression , min_number , max_number )  
This is another overload method of REP, and in this overload version, REP function generate random number between _min_number_ and _max_number_.Lets call this random number *N*, then REP repeat _expression_ *N* times.  
for more information about REP, please visit : [Repetition](https://github.com/mostafa-asg/EasyGen/wiki/Repetition)  

### TODAY()
generate current date.  

### TODAY( pattern )
This is another overload method of TODAY, if you want to control the output, you can specify _pattern_. _pattern_ is any valid SimpleDateFormat's pattern in Java.For more information about valid _pattern_, check SimpleDateFormat [documentation](http://docs.oracle.com/javase/6/docs/api/java/text/SimpleDateFormat.html)

### DATE()
generate _random_ date between 'January 1,1970 00:00:00 GMT' and today's date.  

### DATE( startDate )
generate _random_ date between _startDate_ and today's date.  
 
**parameters :**  
1. _startDate_ must be in this format ``_yyyy-MM-dd H:m:s_`` and must between two single quote. **Example** : '2012-09-18 15:23:33'  

### DATE( startDate , outputPattern )
generate _random_ date between _startDate_ and today's date.  

**parameters :**  
1. _startDate_ must be in this format ``_yyyy-MM-dd H:m:s_`` and must between two single quote. **Example** : '2012-09-18 15:23:33'  
2. _outputPattern_ is any valid SimpleDateFormat's pattern in Java.For more information about valid _pattern_, check SimpleDateFormat [documentation](http://docs.oracle.com/javase/6/docs/api/java/text/SimpleDateFormat.html)  

### DATE( startDate , endDate , outputPattern )  
generate _random_ date between _startDate_ and _endDate_.  

**parameters :**  
1. _startDate_ must be in this format ``_yyyy-MM-dd H:m:s_`` and must between two single quote. **Example** : '2012-09-18 15:23:33'  
2. _endDate_ is similar to _startDate_
3. _outputPattern_ is any valid SimpleDateFormat's pattern in Java.For more information about valid _pattern_, check SimpleDateFormat [documentation](http://docs.oracle.com/javase/6/docs/api/java/text/SimpleDateFormat.html)  

### TIMESTAMP()
generate current time as Unix time (also known as POSIX time or epoch time) 

### TIMESTAMP(from)
generate Unix time (also known as POSIX time or epoch time) between from and current time

### TIMESTAMP(from,to)
generate Unix time (also known as POSIX time or epoch time) between from and to

### PAD_LEFT( expression , minLength , fillChar )
**parameters :**  
1. _expression_ is any valid EasyGen expression  
2. _minLength_ is the minimum length that you want to be filled  
3. _fillChar_ is a character to fill  
**Example :**  
```
PAD_LEFT(abc , 5 , *) generate the output of **abc
PAD_LEFT(abcde , 5 , *) generate the output of abcde
PAD_LEFT(abcdefg , 5 , *) generate the output of abcdefg
``` 

### PAD_RIGHT( expression , minLength , fillChar )
**parameters :**  
1. _expression_ is any valid EasyGen expression  
2. _minLength_ is the minimum length that you want to be filled  
3. _fillChar_ is a character to fill  
**Example :**  
```
PAD_RIGHT(abc , 5 , *) generate the output of abc**
PAD_RIGHT(abcde , 5 , *) generate the output of abcde
PAD_RIGHT(abcdefg , 5 , *) generate the output of abcdefg
``` 

### IDENTITY( seed , increment )
Generate a number which start from seed.Subsequent call, will increase the generated number by _increment_.  
**Note :** The first call of IDENTITY always must be with two parameters.The subsequent call you can omit the parameters and just write _IDENTITY()_

### MD2()
Generate random MD2 digest as a 32 character hex string  

### MD5()
Generate random MD5 digest as a 32 character hex string  

### SHA1()
Generate random SHA-1 digest as a 40 character hex string  

### SHA256()
Generate random SHA-256 digest as a 64 character hex string  

### SHA512()
Generate random SHA-512 digest as a 128 character hex string



