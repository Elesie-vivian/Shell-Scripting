# Shell-Scripting

## OVERVIEW

This project demonstrates the basics if shell scripting showing how to create directories using ubuntu 

virtual box , how to use text editors to develop a shell script, how to set permissions as well as value 

initalization.


We start by creating a folder on ubuntu called **shell-scripting**

Using the vim editor we create a file called**my_first_shell_script.sh** and develop a code on it


![alt text](<Images/Image 1.PNG>)

![alt text](<Images/Image 2.PNG>)


![alt text](<Images/Image 3.PNG>)

We proceed to save the code and change into the **shell scripting** directory using the **cd** command.

Next we use the **ls -latr** command to confirm that the file is dully created


![alt text](<Images/Image 4.PNG>)

Note: the above specifies who has permission and the type of permissions they have to the file.

However no one has the execute (x) permission, therefore the file cannot be executed.

To execute the script, we run command:

./my_first_shell_script.sh

![alt text](<Images/Image 5.PNG>)


Notice above that the command returned permission denied error.

Therefore the file needs the necessary permissions to run the script successfully, also notice "bash" at 

the beginning of the message, showwing that the error message is comming from the **Bash shell** itself.

We then proceed to add the permission required using the command:

chmod +x my_first_shell_script.sh


![alt text](<Images/Image 6.PNG>)

Next we evaluate to ensure that the folders and usedrs are created accordingly.


![alt text](<Images/Image 7.PNG>)


## Variable Declaration and Initialization


Variables are essential for creating dynamic and flexible programs. They store data of various types such 

as numbers, strings, and arrays.

To assign value to a variable we use the equal(=) operator and assess thier value using the variable name 

preceded by a $ sign.

Example: Assigning value to a variable:

name="John"


## Retrieving Value from a Variable

After assigning value to variable, you may ask, how then can I use it?

One of the ways of doing this is by echoing it back to the console. This is done using the echo command in shell scripting.

echo $name

This command instructs the scrtipt to print the value of name to your screen. In this case the output would be John.


![alt text](<Images/Image 8.PNG>)

With this we have seen that the echo command is used to print a variable which stores a value.