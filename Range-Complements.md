Two sets can also be "subtracted".For instance if you want to generate random nuumber between 1 to 100 but not [55,56,57] you can write it as :  
```
[1..100]-[55..57]
```
**NOTE :** add and subtract operation on Range are left associative.  
**Example**
```
[1..10]+[11..20]-[7..9]
```
The above statement first add [1..10]+[11..20] then subtract it from [7..9]
