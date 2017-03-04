Ranges are great to generate only one random data.if you want to repeat this process *N* times, you can use **REP** function:
```
REP( [a..z] , 3 )
```
**output** : generate 3 random character between *a* to *z*.Some possible outputs could be : **hck** or **dnb**
The above statment generate random string which lengths is exactly 3.Rep can also use to generate random variable length string.  
**Example** :  
```
REP( [a..z] , 3 , 10 )
```
The above statment generate random length string which minimum length is 3 and maximum length is 10.Some possible outputs could be : **hyrtd** or **byqtrwzp**

**Example** : to generate random string which has exact length of 10, and start with **f** and ends with **x** or **y** or **z** you can write :
```
f REP( [a..z] , 8 ) [x..z] 
```
**Example** : generate random url with minimum length of 3 and maximum length of 20 that contains [a..z] characters and start with **http** or **https** and ends with **.com** or **.net** or **.org**
```
[http | https] :// REP( [a..z] , 3 , 20 ) [ .com | .org | .net ]
```
The above example generate just one url. You can use REP function to repeat everything. So if you want to generate 1000 url as same as above you can write :  
```
REP (
[http | https] :// REP( [a..z] , 3 , 20 ) . [ com | org | net ]
, 1000
)
```
