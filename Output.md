In EasyGen you can send generated output to a File or Console(standard output).To do that you can use pre built functions that EasyGen provides for you.

### CONSOLE( expression )
**parameters :**  
1. _expression_ is any valid EasyGen expression  
*CONSOLE* writes the generated data to standard output.

### FILE( expression , path )
**parameters :**  
1. _expression_ is any valid EasyGen expression  
2. _path_ the output file path  
**FILE** writes the generated data to a file.If file already exist, It will throw an exception.

### FILE( expression , path , append )
**parameters :**  
1. _expression_ is any valid EasyGen expression  
2. _path_ the output file path  
3. _append_ if true, the generated data will be append to the file  
**FILE** writes the generated data to a file.This is another overload of FILE function.You can control the append behavior in this overload.If append is false and file already exist, It will throw an exception.

