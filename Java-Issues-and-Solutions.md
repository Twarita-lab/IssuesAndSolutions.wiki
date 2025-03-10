# AutoIT
1. java.io.IOException: CreateProcess error=5, Access is denied:
> Check if you have provided the correct .exe file path with Filename and extension for Runtime.getRuntime().exec("filePath") command

2. CreateProcess error=216, This version of %1 is not compatible with the version of Windows you're running. Check your computer's system information and then contact the software publisher
> For AutoIT Script, after writing the script you need to save it as default. This saves it as .au3 file.
Then you need to Right Click on the File and Compile it as x86 or x64 depending upon the installation option selected for AutoIT. 
If you don't compile and just save the file as .exe then the above error will occur

# Constructor
1. The constructor ConstructorDemo() is undefined
> You created a parameterized constructor for the class and are now trying to call the class without a parameter.

# Regex
1. Exception in thread "main" java.util.regex.PatternSyntaxException: Unclosed group near index 1
>As brackets () are used in Regex, if your pattern needs "(" as a character; you need to either put it as "//(" or "[(]". Otherwise, this error comes.

# Data Types
1. Operation on integers returning -ve result.
> This might be because the returned result exhaused intergers value limt ((2^32) - 1). 

> Use BigInteger class instead of int. 
	Initialize Big Integer as BigInteger x = new BigInteger("0");
	Addition operation: x.add(BigInteger.valueOf("1"));
	
> Reeference: https://www.tpointtech.com/java-biginteger



