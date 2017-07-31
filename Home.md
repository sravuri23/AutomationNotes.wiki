**Introduction to BDD with cucumber for Java?**
-	BDD (Behavior driven development) is a second-generation, outside-in, pull based, multiple-stake holder, multiple- scale, high-automation, agile methodology.
-	It describes a cycle of interactions with well defined outputs, resulting in the delivery of working, tested software that matters. – Dan North
-	Importance of conversations: Having conversations is more important than capturing conversations is more important than automating conversations. – Liz keogh
-	BDD is all about collaboration and communication
-	Cucumber facilitates that collaboration.
-	Cucumber features are like a living documentation and is a reliable and authoritative source of information on system functionality, which any one can easily access. It is reliable as the code, but much easier to read and understand. - Gijko Adzix

In BDD we work with 3 Amigos:
User Stories & Acceptance criteria- Examples -open questions (Knowns & Unknowns)

What is cucumber?
Features – These are written in plain text file using Gherkin syntax
-	Scenarios
Steps
-	Gherkin
Glue Code 
 Step definitions- These are written in any of the programming language
-	Ruby
-	Java
-	C# & others
Application – No matter what language the application is written 
Gherkin fundamentals:
The features and step definitions maps together (Glue) using regular expressions 
Installation:
Libraries from mvn
 repositories
Cucumber core
Cucumber java
Cucumber jvm deps
Gherkin





**What is Junit and TestNg?**
Both TestNG and Junit are testing framework used for unit testing. TestNG is similar to Junit. Few more functionalities are added to it that makes TestNG more powerful than Junit.
TestNG is a testing framework inspired by jUnit and NUnit.
Both Junit and TestNg uses annotations and almost all the annotations looks similar. TestNG uses @BeforeMethod, @AfterMethod similar to @Before, @After in Junit4.
Suite Test:
Suites are used to execute multiple tests together. Suites can be created using both TestNG and Junit4. However, suites are more powerful in TestNG as it uses very different method for execution of tests. 
Below class describes use of suite while working with JUnit4:
package guru99.junit;		
import org.junit.runner.RunWith;		
import org.junit.runners.Suite;		

@RunWith(Suite.class)				
@Suite.SuiteClasses({				
    SuiteTest1.class,			
    SuiteTest2.class,			

})		

public class JunitTest {		
// This class remains empty,it is used only as a holder for the above annotations		
}
Using TestNG
TestNG uses xml to bundle all tests at one place. Below xml describes use of suite while working with TestNG:

<!DOCTYPE suite SYSTEM "http://beust.com/testng/testng-1.0.dtd" >
<suite name="My test suite">
<test name="testing">
<classes>
<class name="com.guru99.SuiteTest1" />
<class name="com.guru99.SuiteTest2" />
</classes>
</test>
</suite>


**What is the purpose of automation?**
To reduce the execution effort, to do the regression test
Why we need automation framework?
Automation framework is a set of best practices and guidelines/rules that works well for your automation and makes your automation 
Best answer: Framework is structured way to arrange our scripts, page library, reports and logs
Benefits:
•	Easy to use
•	Easy maintainability
•	Easy to understand application scripts
•	Less complex
•	Easy to make scripts
•	Easy to run our scripts
•	East to debug our scripts
•	Easy to create custom reports
•	Easy to do configuration changes
•	Easy to fix scripts on failure
What is page objects framework?
•	Page Objects Framework is a design pattern which has become popular in test automation for enhancing test maintenance and reduce code duplication
•	In this design pattern, to interact or work with a web page, we create an object- oriented class for that web page.
•	Then the test calls the methods of this page by creating a page object whenever they need to interact or work with that webpage
•	A web application or website will be having multiple web pages and each page offers different services and functionalities
•	For example, there will be different pages like Home page, Login page, Registration page and each page offers a specific set of services
•	Services offered by login page is like 
Public class LoginPage
{

loginAs(username,password)
getTitle()

}
•	In page objects framework, each page in the web application/website we consider as an object. Then framework is:
	Each webpage in the web application is represented by a class
	Each service/functionality is offered by a webpage is represented by a method in the respective page class
	We will be having our tests calling these methods by creating objects of page classes

**Why you should use page objects Framework? Advantages?**
•	There is a single page class for the services or functionality offered by the page rather than having the code for these services scattered throughout the tests
•	There is a clear specification between
	Test code like test steps and assertions
	Page specific code like page functionality, locators
•	If there are UI changes for the page, only the code with in the page class needs to be changed and our tests don’t need to change
What are Framework Guidelines:
•	Public methods of page object represent the services offered by the webpage
	EG: loginAs(username, password) method from loginPage class should be public
•	Try not to expose the internal details of the page
	E.g: web elements, web driver should not be public
•	Page objects should never make any verifications or assertions. This should be done in your tests
•	Page objects methods should return other page objects on navigation to those other pages
	E.G. LoginAs method returns Welcome page object
•	We write framework only once and but we write multiple tests using the framework. So make  sure framework is making tests easy to write.

**What is cucumber?**
Cucumber is one of the tools that implements BDD

What is POM? (Page object Model)
POM is a kind of design in which each page is made as java class.
In which each page has object of the corresponding page and action to the object.
In POM each object has corresponding Method (E.G. Every  element)
Method name has been given based on the action of the of the object.

What are the Advantages of page object?
•	UI flow and object has been separated from test scripts
•	Methods name are more meaningful
•	Scripts maintenance is easy
•	Test cases are easy to understand
•	Methods are used as positive and negative since verification are separated from method

**Interview question:**
Explain framework components:
-	Automation Project name E.G. Audi store project
-	We need to create folder and inside folder we create packages
- Package is nothing but creating a folder structure that may consists of java class, excel file, properties file, data file
1.	Config properties folder
-	Application URL
-	Application User name
-	Application password 
-	Browser Type
2.	Excel Reader folder
-	Which has all methods to read data and write data
3.	Screen shot folder
-	A place where we store screen shot on failure
4.	Log Folder
-	A place where we will store logs
5.	Application locators (Properties files folder) –
6.	Page library folder- 
-	Here we will keep all properties file (properties are nothing but your locators)
-	Page library Folder- 
-	Here we will create all pages and methods of pages 
e.g. Loginpage.java, p1. Java, p2 .java
7.   Test base folder –  
-Here we have all objects initialisations E.G: Loading property files, installation of browser objects, excel sheet initialisation, Returning web element

8.	Test Utils Folder- This package links or connects all the above packages                  
-	Here we have all utility methods like we can provide webdriver api to make cutom api
-	Application specific Methods
9.	   Test scripts folder 
-	Here we have scripts based on Modules E.G. payment page, checkoutpage, login page, product details page
10.	Custom listener- it will override method of listener
-	Here we have listener class we create folder and will have a class
11.	Test NG suite XML – This helps to create a suite for test cases and can run all the tests

           12. Build.xml -  To invoke all the tests we can use cmd or build tool e.g. Maven or ant























**Module-1: **

Core java 
Datatypes Mostly used in Selenium:
Int
Int a = 100;//32 byte long
Long
Int b = 200//64 byte long
Double- Allows decimal values
Double c = 100.50
Char – accepts single integers or strings
Char c = ‘A’;
Boolean e = true;
It will only store true or false

Conditional operators: This will be used on if conditions
	,  < , >=, <=, ==,!=













**Module-2**
Loops:
While loop disadvantage:
If we do not give increment or decrement operator. It will be stuck in infinite loop. It keeps printing the same value again.
E.G:
Int I =0; //intialisation
While(i<10){//condition
System.out.println(i);
I++; // increment or decrement operator. if this operator is not given it will suck in infinite loop
In a do while loop, statements are executed without testing the condition, the first time. The second time only condition is observed. In while loop the condition is tested first and then only statements 

Do while loop:
All the loops will be executed as long as the condition is true.this loop is used when there is a  need to repeatedly execute a group of statements as long as condition is true
If the condition is false, then repetition will be stopped and flow of execution comes out of do..while loop are executed. Hence while loop is more efficient than do while loop

int x=1;
		
	do {
		System.out.println(x);
		x++;
	}while(x<=10);
	}

For loop:
For loop overcomes the above disadvantage of while loop.
for (int I=0; I <10; i++);
System.out.println(i)
As all the statement is written in one line, there is no chance of missing the increment or decrement operator.
Basic motive for both the loops are same, but the syntax is different. For loop is most widely used loop.
The for loop is also same as do while and while loop, but it is more compact syntactically. The for loop executes a group of statements as long as a condition is true

Advantage:
To repeat sets of test data. Iterate through every row in excel.
Arrays:
There are 2 types of arrays. In selenium we use mainly 2 dimensional arrays.
Single dimensional array:
It is like a memory location in which we can store multiple values. It will have sections and index. It is like every house has a house numbers. Like we recognise house by house number.
Index of array will start from ‘0’
String str[] = new string[5];
            //read the data from xls and put it inside the array
		// A string array can not hold integer array
		// char array can not hold int etc.
		//cross data types can not be stored
		//disadvantage is we have to declare the numbers upfront
To handle cross data types we create object array E.G. if we have test data that contains street name, zip code 
Object array [] = new Object[4]

Two dimensional arrays:
                             //[rows][cols]
		String x[][] = new String[3][4];
		
	
		//first row
		x[0][0]="A";
		x[0][1]="B";
		x[0][2]="c";
		x[0][3]="d";
	     
		//second row
		x[1][0]="A1";
		x[1][1]="B1";
		x[1][2]="c1";
		x[1][3]="d1";
		
		
		//third row
		x[2][0]="A2";
		x[2][1]="B2";
		x[2][2]="c2";
		x[2][3]="d2";
		
In an object array we can store multiple data types. When working with selenium we use object arrays.
		
		Object ar[] = new Object[5];
		ar[0]= "Hello";
		ar[1]= 102323;
		ar[2]="333";
		ar[3]="true";
		ar[4]=34.44;
				
**Methods/Functions: ** 
We want to allow consumers of our objects to still be able to see the value, even if they can't change it. So how do we let them get the value then, you ask? Well the answer is we build a method that exposes a value. Well we have used system.out.println is itself a method. 
Now remember what I said that developers modelling the real world objects focus on two main characteristics which are state and behaviour. 
It is an independent small unit of execution. 
A method represents a group of statements that perform a task. Here ‘Task’ represents a calculation or processing of data or generating a report etc. 
A method has two parts:
•	Method header or method prototype
•	Method body
Method header or Method prototype:
It contains method name, method parameters and method return data type. Method prototype is written in the form:
 returndatatype  methodname(parameter 1, parameter 2,..)
Here method name represents the name given to the method. After the method name, we write some variables in the simple braces. These variables are called parameters. Method parameters are useful to receive data from outside in to the method. This data can be used by the method. Return data type is written before the method name to represent what type of result/data the method is returning. 
Below the method header, we should write the method body. Method body consists of a group of statements which contains logic to perform the task. Method body can be written in the following format. For example we want to write a method that calculates sum of two numbers, it may contain body as shown here.
{
Statements// here you can write any logic if, else conditions, loops, calculations etc..
double c = a+b;
System.out.println(“sum of two = “ +c);
}

We can pass any number values in to the method. The following is the example of parameterised method.
	public static int sumALL(int a, int b, int c){
      int sum = a+b+c;//local variable- life is limited to this method
	System.out.println(sum);
             
sumAll(3,4,5) This sumall method can be called inside the object any number of times with any arguments
if a method returns some value, then a return statement should be written within the body of the method as:
return x; //return x value
return(x+y); return sum of x an y
return -1; //return -1
return obj; //return object obj
return arr; //return array arr
{
double c = a+b;
return c;
}
What are instance methods?
Instance methods are the methods which act on the instance variables of the class. To call the instance methods, we should use the form: objectname.methodname()



















**Module-3**
What is an object?
Objects and software allow us to express and model things that we have and use in real life. Programmers have discovered that all real-world objects share 2 important characteristics they have state and behaviour. By creating an object in code that maintains its own state and presents its behaviour for usage. It allows you to hide how things are actually working from users of your object. A great example of this is a ring that has some state is it on or off what station is it? [MUSIC] And it also has some behaviour that it exposes to the use for the power on change the station. How does it actually work? I have no idea. It's inner workings are hidden from me but its behaviour is exposed and I can manipulate the state that allows me to change. 
There are little toys that serves candy when you flip back their head. They usually have different character heads on them and they're collector's items, like the one from Star Wars, the hero, Yoda. So, let's see, it definitely has some state. Is it empty? Nope. How many are in there? It looks like there's about ten. There's also some behaviour, right. Namely its job dispense when we do this. It changes the state of the Pez dispenser. Now there are ten and now there's nine and it can also be loaded like I could add more peasant here and would also change state. Come to think of it. All Pez dispensers kind of work the same. They just have different character heads. If we imagine the factory where these are made. I bet there is some sort of master blueprint of the Pez dispenser that is use to create each one of these. And then customizes the character for each one that comes through. This blueprint used to create objects in Java is called a class. (Source Treehouse)
In the object, all the non-static variables of the class will reside.
E.G:
Variables
Methods
Book Definition: Object is an instance of the class. With the help of objects, we can initialise variables or methods more than once.
Car c1 = new car
C1 is the reference to the object
New car is the object
C1 will point towards that object in the memory
We can call methods and variables inside the object
E.G:
Car c1 = new car();
C1.mod = “merc”;
C1. Price = 232323;
C1. Wheel = 4;
C1.start();
C1. Accel(); //method
With the help of object we can initialize the variables and methods more than once.

Constructor:
The purpose of the constructor is to initialise variables. The Constructor name and the class name should be same, it is similar to method. And the constructor’s name should end with a pair of simple braces.
For example, in person class we can write constructor as:
Person(); //default constructor.
{
}
A constructor may or may not have parameters. Parameters are variable to receive data from outside into the constructor. If a constructor does not have any parameters it is called ‘default constructor’. If a constructor has one or more parameters, it is called ‘parameterised constructor’. For example, we can write parameterized constructor as:
Person (String s, int i)
{
} 
A constructor does not have any return value. Not even ‘void’. Recollect, if a method does not return any value, we write ‘void’ before the method name. That means the method is returning ‘void’ which means nothing. But in case of a constructor, we should not even write ‘void’ before the constructor. It will not have static or void keyword next to it. 
Instead of writing multiple lines of code for multiple objects, we can use constructor.
Constructor will help us to initialize the class
It will not have any return type
Constructor overloading means using the same name with different parameters
A constructor is automatically called and executed at the time of creating an object. While creating an object, if nothing is passed to the object, the default constructor is called and executed. If some values are passed to the object, then the parameterized constructor is called.
For example, if we created the object as:
Person Raju = new person(); //here default constructor is called
Person Raju = new person(“Raju”, 22)//here parameterized constructor will receive “Raju” and 22.
A constructor is called and executed only once per object. This means when we create an object, the constructor is called. When we create second object, again the constructor is called second time.

Interview question on constructor:
When is a constructor called, before or after creating the object?
A constructor is called concurrently when the object creation is going on. JVM allocates memory for the object and then executes the constructor to initialise the instance variables. By the time object creation is completed, the constructor execution is also completed.
When the developer does not write any constructors in a class, then java compiler writes a default constructor and initializes the instance variables with default values.

Constructors	Methods
A constructor is used to initialise the instance variables of a class	A method is used for any general purpose processing or calculations
A constructor name and class name should be same	A method name and class name can be same or different
A constructor is called at the time of creating an object	A method can be called after creating the object
A constructor is called only once per the object	A method can be called several times on the object
A constructor is called and executed automatically	A method is execute only when we call it

What is constructor overloading?
Writing two or more constructors with the same name but difference in the parameters is called constructor overloading. Such constructors are used to perform different tasks.
Interview question:
“This” keyword:
To refer to the current object we will use ‘this’ key word.  When we have same name in global variables and local variables, we will be using “this” keyword to reference local variables.

E.G. 
Public car() {
}



Static- Non static:
Java is an object-oriented programming language, which means we need an object to access any method or variable inside or outside the class. However, there are some special cases where we don’t have any object (or instance). In order to access static methods, we do n’t need any object. As a thumb rule, non-static method can’t be accessed without an object (or instances).
(http://beginnersbook.com/2013/03/constructors-in-java/)
Static 
We can declare global variables as static and can be used across or common for all the objects and car class.
E.G: Static int wheels;
//global variables- used across all methods/functions - conditions
Public static void main(string[] args) {//static method}

Public static void sum() {// static function
int i =100; // local variable
}
Non-Static
Public void sendmail() { //non static}

Why is the main method static in nature?
Java is able to call main method of the class without creating an object. Main method gives route to start the program.
When java executes the program, it executes without creating objects of the class. It is not mandatory for JVM to have objects of the class. 
Objects and references:
Car a = new car ();
Car b = new car();
Car c = new car();
Here we are referring new car object to ‘a’

Module-4

Inheritance:
Child class inherit all the properties of the parent class as well as we can create new methods in child class.
If we create third class we can call all the features/methods from parent and child class.
Sometimes a requirement changes we can add new method in child class.
We cannot extend two classes at a time by putting coma in java.
Child class will have methods/features of itself and also methods inherited from parent class.
Method Override:
If we are extending or implementing a class we present the same method in child class as it was there in the parent class.
We can override the methods in child class inherited from parent class with an annotation @override
Overriding is having a same method name and overriding that in a new class.
E:g: Some times when a new phone comes up we can use all the features/method from parent class.


Interface:
The root of inheritance actually started from the concept of interface. Interface is something which is abstract (incomplete).
The website is an interface to us. In the website we can see how things are displayed but we do not know how things work in the background.
Similarly, in java we have interface concepts. Interface describes what the application supposed to do.
We can create an interface from the package by right clicking. In the interface, we declare methods but methods are not implemented.
E.G: public class FortisHospital implements Hospital{ }
If we mouse hover on Fortis hospital we get an option to Add unimplemented methods. Click on it, that will import all the methods from hospital. It will be same like inheritance. But the methods hospital are not implemented. It has to be implemented in Fortis hospital class.
It is mandatory to implement all the methods in parent class. 
Why we need interface?
It gives consistency in the code, if some ones come tomorrow and look at the code they can easily judge all the methods in child classes are implemented from the parent method.
Interface defines a contract. The reason is whosever is going to use implement interface they have to implement methods in interface.
Web driver is an interface.
We cannot create an object of an interface. It is illegal to create as it is an abstract. But we can call the methods from interface.

Abstract Class and its usage: Abstract class is something which is incomplete and not having all the features of the class which it is extending or implementing.
It is mandatory to implement all the methods from hospital interface. In order to avoid this mandatory requirement, we use abstract keyword in the class.
As this abstract class want only few methods from interface we use abstract(incomplete).
E.G. public abstract class Street hospital implements Hospital { 
       }

We cannot create an object of abstract class. We can only create objects of concrete class.

Object Class:
There is an inbuilt class in java called object class. It is the parent class for all the classes. This will be useful in TestNg. If the class is not extending it is called object class.

Overloading:
The name of the method/function remains the same but the number of input parameters differ.
E.G.
public void operate(){
		System.out.println("CityHospital operating");
	}
	
	
	public void operate(String patientName){ //having the same method name but added string patient name this is called overloading a method.
		System.out.println("operating kumar");
	}
	
One method with different input parameters. Here the method name remains the same.

Module 5:
Packages:
To keep all the javaclass files more organised we create packages and under packages we will create classes related to that module.
Classes from the same package can access directly. If we want to use classes from different packages we need to import.
To access different java class files from one package to another we need to import.
To import a class from different package, write the class name and click on space bar. It will import the package automatically.
If we have to import 2 packages we can write import keyword single time.
E.G. import pacakgename.*;

To find the classes when the package explorer is closed. Go to window option in eclipse and click on show view and package explorer.
To view the classes inside the package use any of the below commands and search typing the class name. Auto suggestion will bring the results

CTRL + SHIFT+R 
Or
CTRL + SHIFT+T 

We can copy classes from one package to another package and paste but there will be no package name written. We have to write the package name manually.

Good Features of eclipse:

When the console is closed, Go to window option in eclipse and click on show view and click on console.
To import a new project click on file and click on import and select import to the existing projects in to workspace and click next and browse the projects and import.

Accessing modifiers – public, private, default, protected
Public: whatever we declare as public can be accessed anywhere.  On declaring public, we can access from any package or any class.
//public- Any package
	public void readCelData(){
		
	}
	
Private:  which can only be accessed with in the class.

	//private-only be accessed within the class
	private static void racing() {
		System.out.println("bikeracing");
We cannot declare classes as private in java.  We can only make variables and methods inside the class will have access modifiers like public, private, protected etc.
Default: Only be accessed within the class and classes in the same package
Protected: only be accessed within the class, classes in the same package and child classes in different packages. This is kind of extension to default. Any class which is extending can be used.
MODIFIER	Class	Package	Subclass	World
Public	Y	Y	Y	y
Protected	Y	Y	Y	N
No modifier	Y	Y	N	N
Private	Y	N	N	N

Once we declare a variable as private the variable cannot be accessed outside the class. Nobody else knows about this, not even instances of that class. Now this kind of hiding is used for very deliberate purposes. This is called encapsulation. 
But to allow the consumers to access the value, we build a method that exposes the value. 
Exception Handling:

We need to report something wrong has happened and the statements to be ignored. We use try catch block.
to catch exception.
package exception_Handling;

public class Division {

	public static void main(String[] args) {
		
		try{
			
		System.out.println("A");
		int i = 2/0;
		System.out.println("B");
		System.out.println(i);
		}catch(Exception e){
			System.out.println("some error" + e.getMessage());
			e.printStackTrace();
		}
		
		System.out.println("C");
	}

}

 In the console system display the line number where the exception happens including the line number. If we click on that line number control goes there and the line will be highlighted. Also, we can use CTRL+L to navigate to that line directly.
Exception is an inbuild class in java.  There are many types of exceptions.
Exception can be caught at any level.  This is all about exception and exception handling with try catch block.
The Importance of the exception handling is that it does not allow the program to terminate. It sees the error and report the error and continue the program.
There can be number box exception, array out of bound exception.
Exception happens when we write the program incorrectly.

Exception Types:
Runtime exception- Illegal argument exception- NumberFormatException- Arthimatic exception-indexoutofbounds exception- Arraysindexoutofboundexception
IO exception- Filenotfoundexception-socketexception
Error-OutofMemoryError-LinkageError—Stackoverflowerror
Errors are different- Sometimes JVM went out of memory.
In Selenium, we use both errors and exceptions. From errors, we cannot recover but from exception we can recover by writing try and catch.
 Throwable is the superclass of both errors and exceptions. Instead of writing exception we can write ‘Throwable’ e. When we write throwable we can catch both exception and errors. 

Final and Finally:
When we open the DB connection through java, we need to close the database connections. No matter what when the exception comes up as well finally gets executed. For example in selenium we write code to open the browser and no matter what happens like an exception comes we have to make sure that in the end we want to close the browser, we use “finally” to close the connection. 
What is the difference between final and finally:
Final is completely different to finally. Once we declare final in the variable, we cannot change it even it is a global or local variable level. It is mandatory to initialise the final variables else it will show error. Final has to be initialised with some value.
E.G. final int z; //this will give an error
Int z =100; // will work. It has to be initialised with some value.
Throw and Throws: 
We can deliberately throw an exception. For example in selenium there are 100 tests and would like to execute only 50 tests we use throw.
There are 2 types of exceptions:
When we put Thread.sleep(5000) auto suggestion comes up. Use Add throws declaration.
1.	Checked exceptions – It happens at the compile time we need try and catch block.
2.	Unchecked exceptions- we do not have to do anything.
“Throws” is something which tells that a method is capable of throwing exception. Using  
E.G. public void main (String[] args) throws InterrputedException{
}
We can use either throw or throws.
In selenium, we will try to find a link and the link is present in the page but not visible in the page. There are different exceptions in selenium.
Element not found exception
Element not visible exception
 Need of exception handling in selenium framework:
 When we are running automation scripts we do not want to application to stop. We need application to run and provide results whatever if it passes or fail.
If we are coding, we should make sure there are no null pointer exceptions. When we call methods from other classes we have to ensure that methods are declared or initialised correctly.

Module6:
Collections API:
The drawback of arrays is that size of arrays is fixed, if we declare an array and say size is 4 or 5 then it will be fixed. Sometimes we require dynamically growing arrays which grows with time. We can add any number of elements in to that array and it will not run out of space. 
At that time, we require these dynamically growing arrays. So we need fundamentally of collections API of java.
Collections is made of inbuilt classes to overcome the issues of array. Suppose we are automating something using selenium and I want to store all the links on a page in to an array. For doing that we need to know how many links are there in a page, the scenario is that every time the page refreshes the number of links will change and this will actually cause lot of problems and we will not know how many links are required. At that time collections API helps.
ArrayList is an inbuilt class in java which can be used to create a dynamically growing data structure. 
For example we create an object of ArrayList list = new ArrayList();
We need to import the ArrayList class and created an object like above. This array list class might be present as jar file in java. Click on ArrayList  error message and we can import. 
Similar to an array ArrayList also have index like 0,1,2,3,4..

package module6;

import java.util.ArrayList;

public class Collections_API {

	public static void main(String[] args) {
		
	  ArrayList<String> list = new ArrayList(); //we can add as many                  as we want and we will not runout of the space. We can mention data type as well, string int.
        list.add("A");//0
        list.add("B");//1
        list.add("C");//2
        list.add("D");//3
        
		System.out.println(list.get(2));//If we need to extract any element we use list.get
        System.out.println(list.size());//to know the size of the array
        
        for(int i=0; i<list.size();i++){
        	System.out.println(list.get(i));
        }
	}

}

In Selenium, we can use Array_List when we want to extract object in bulk. E.G. If all the 4 buttons having the same properties and it has ‘Go’ button and have to click on the third button. We extract the elements using selenium and store them in the array list and access the index of array list and click on that.
Hash Table:
Both the Array_List and Hash table grow dynamically. The concept of Array_List is completely different to Hash_Table. This is also an inbuilt class and we can create and object of the class. Hash table is  also an inbuilt class in java and we need to create an object of hashtable to use its properties. It has got key value pair. This do not have add, it has put. Put method got two arguments one argument is known as key and the other one is known as value. There is no index but the value of the should be unique. One key can only hold one value, for every key there should be a corresponding value. 
   Hashtable<String, String> table = new Hashtable();
        table.put("name", "satish");
        table.put("place", "India");
        table.put("profession","IT");
        
        System.out.println(table.get("name"));

To store test data we use hash table in selenium. These 2 are widely used concepts and are very useful in selenium. This will help us in designing a selenium framework.
ArrayList is a dynamic data structure which grows with an index. Hashtable is also a dynamic data structure but it grows with keys and values. These concepts are used while creating a frame work.

Reflections API
This will be useful in hybrid framework for keyword driven hybrid framework. 
Module 7:
String class and Methods:
String is an inbuilt class is java. If we write str. We can find lot of string methods in java. 
String str  = “the rains have started here”;
System.out.println(“length is “+str.length());
System.out.println(str.charAT(5))
System.out.println(str.indexof(“hello”));

‘Index of’ method:
“Index of” method is written to verify the string is present in the major string. If the method returns -1 in the console we have to assume that “hello” is not present in the “the rains have started here” string.
“Equals” method:
To compare two strings the below 2 strings we can use the following method. This will be very useful in selenium. We can also use this in ‘if’ statements like e.g:  if str1 is equal to str do this..
String str  = “the rains have started here”;
String str1  = “the rains havenot started here”;
“the rains have started here”
“the rains have not started here”
System.out.println(str.equals(str1));
The output will be returned as ‘false’

“Substring” method:  If we want to cut the string or display part of the string. Enter str. And select begin index and end index method from autosuggestion. 
System.out.println(str.substring(beginIndex, endIndex))
System.out.println(str.substring(0,10));
The output will be “The rains”

“String Split” method:
This is one of the most important string method. If we have to split words out of the declared string. 
E.G: “The rains have started here” and we want every word in the string to be separated and print we can use stringsplit method
We need create an array as follows to print the words separately as below.
String temp [] = str.split(“ “);
System.out.println(temp[0]);
The output will be ‘the’ as we gave the index as ‘0’. If we give ‘1’ it will print ‘rain’. Based on the index number we provide in array box the string words will be split and displayed in the output.
As we know arrays and loops go hand in hand we can also write for loop to print all the split words in one place as and output. Split method is used a lot in selenium.  
	String temp[] = str.split("have");
		for(int i=0; i<str.length();i++)
		System.out.println(temp[i]);
Output:
The rains 
 started here
Convert datatypes:  A text will be read as strings , sometimes numbers we get from application should also read as a string. We can convert data types from int to string.
To convert:
String x = “100”;
Int I = Integer.parseInt 
Integer.parseInt(x);
Here integer is an inbuilt class of java we need to use to convert.
Int is an primitive data type.
“Integer” is an built class represents int. So only we are able to refer class name with method name. If we pass int to string, we should only pass integers, if we add e.g. String x =”100A”
 We get number format exception. 
We can also integer to string.
String z = String.valueof(i);

Reading and writing data from text files:
There is an inbuilt class called ‘File’ in java. We can create an object using that class.
File f = new File (“C:\\testing\\temp.txt”);
We need define the path like above, while creating ‘\\’ is required in java. We need to import packages of ‘File’ class by right clicking. There are lot of methods associated with this ‘File’ class. If we enter f. all the methods available for ‘File’ class will display.
File f = new File("C:\\testing\\temp.txt");
f.createNewFile(); // this method will create a file.
For writing a file we use another inbuilt class called “FileWriter” Similarly like ‘File’ we need to import packages of ‘FileWriter’
Again create a ‘Bufferedwriter’ inbuilt class to write the details in to the file very fast. We need to import packages of ‘Bufferedwriter’ 
Flush method is very important to flush the stream in to the file. That means the text entered is copied in to the file.
Similar to File writer class there is a filereadier class. We need to import packages of ‘FileReader’
BuffereedReader class should also be imported along with the above. 
In selenium mostly we will read them. Also sometime we write test emails we use the above inbuilt classes to write and read.  We will be using to input text in the application. In order to put such big text we cannot hardcode, we will put it in to text file and pick them using above inbuilt classes. 
This will be an interview question, may not be useful much in the selenium.
public class Creating_Reading_Writing_Text_Files {

	//create a file
	//write
	//read	
	
	public static void main(String[] args)throws IOException {
		
		//creating
		File f = new File("C:\\testing\\temp.txt");
		f.createNewFile();
		
		//writing
		FileWriter w = new FileWriter("C:\\testing\\temp.txt");
BufferedWriter out = new BufferedWriter(w); //we are using      constructor
     		out.write("hello i am satish learning automation");
		out.newLine();
		out.write("This is new line");
		out.flush();//this command will flush the stream in to the file
		
		//reading
		
		FileReader r = new FileReader("C:\\testing\\temp.txt");
		BufferedReader bfr =new BufferedReader(r);
		String x = "";
	
		//System.out.println(bfr.readLine());
		//System.out.println(bfr.readLine());
		//System.out.println(bfr.readLine());
	
		
while((x = bfr.readLine())!=null){ //to read all the lines we   can use while loop
			System.out.println(x);

Property File:
This topic is very important. In framework, we will be building lot of property files. We create a package and right click and go to > other > General > select file > name it as property file. E.G: employee.property
Reading this  (.property file) is very easy in java. If we change something in property file, it can be automatically changed during execution. We do not have to change in code. We can also store elements (xpaths, css,) in a property file. We can keep everything using property file.
How to read a property file?
Right click on the properties file created and go to the bottom and select properties and copy the location which path.
 To read the properties file in java we have inbuilt java class called ‘Properties’. We need to import the package of ‘Properties’  
Later import inbuilt java class FileInputStream ip.
Paste the location from config file as below and add double slashes.
public class Reading_PropertiesFile {

	public static void main(String[] args) throws IOException {
		System.out.println(System.getproperty(“user.dir”));
		Properties prop = new Properties();
FileInputStream ip = new   FileInputStream("C:\\Users\\satish\\workspace\\AshishPractice\\  src\\config\\Employee.properties");
		prop.load(ip);
		
		System.out.println(prop.getProperty("name")); //this will get     the properties from the file.
		System.out.println(prop.getProperty("Hobbies"));
		System.out.println(prop.getProperty("DOB"));
		
	}

}

There will be error use throw exception by right clicking on the error.
“Input stream” object is pointing to the path of file which has to be read. “Prop” is the object used to help read the file and get the content. 
The last line we have to write is prop.load(ip) here Ip is pointing toward the above file path.
Summary:
In this way we can have a loosely coupled framework where in all the test parameters, test data can be controlled from the properties file.
E.G propertyFile: 
name = satish
age=33
city=us
DOB=23/3/1981
#Hobbies=Football,BasketBall,ComputerGames
If person change the city from London to US  we can simply edit the properties file. It is better to write all the properties in lowercase to avoid null in the output.
For example:  if we want to delete something in property file it is better not delete use # to comment, as it may be useful for the future.
If we hard code the path and it is used in some one system it will not work. To avoid the situation there is a command.
System.out.println(System.getproperty(“user.dir”)); This will give the current project which I am working.
Replace the path till SRC with (System.getproperty(“user.dir”)) and append source folder to it.
It will look like below.
FileInputStream ip = new FileInputStream(System.getProperty("user.dir")+"\\src\\config\\Employee.properties");
	
This will give the path to the program at the runtime. Even if the project is moved to some other machine it will again work because it works on runtime as the path is not dependent on location of the file now.
In future if we were asked to deploy the project in a different server, it will be difficult so, If we use this it will become easy to add the path and append the src to it.
Remember system.getproperty(“user.dir”) will return the current project directory path. In local machine the path might be as follows: C:\\Users\\satish\\workspace\\AshishPractice
But in server where the project has to be deployed the path might be different. 
POI api> To read Microsoft excel:
Download the POI file from the below location:
https://www.apache.org/dyn/closer.lua/poi/dev/bin/poi-bin-3.16-beta2-20170202.zip
learn about poi api using below link:
http://poi.apache.org/spreadsheet/quick-guide.html
There are many features available related to work sheet in the above link. The important topic is reading and writing.
Reading and Rewriting Workbooks: we can find the link from the above location and change the location of where the worksheet is located inside the brackets.
There are work book, sheet, row, cell are inbuilt classes in POI api. 
InputStream inp = new FileInputStream("workbook.xls");// we create an object of inputstream and in the brackets we have to give the path of the workbook.

    Workbook wb = WorkbookFactory.create(inp);//workbook is an inbuilt class we create an work book object and then sheet
    Sheet sheet = wb.getSheetAt(0);//inbuilt class
    Row row = sheet.getRow(2);//inbuilt class
    Cell cell = row.getCell(3);//inbuilt class
    if (cell == null)
        cell = row.createCell(3);
    cell.setCellType(CellType.STRING);
    cell.setCellValue("a test");

    // Write the output to a file
    FileOutputStream fileOut = new FileOutputStream("workbook.xls");
    wb.write(fileOut);
    fileOut.close();

We need to name the sheet so that code will read the code. We can use existing Ashish class file as it has prewritten methods which will be useful.
If we want to create data in multiple xls files we need to create a new data file object.
Log4j API for logging:		
We develop a script in selenium containing 25 tests. When the tests run we need to know one of the test number 12 is failing and want to know what actually happened in the test case. E.G. browser not opened, element not found.
It will have time stamp to determine the time of failures and also can keep a track on what is happening on when actual test cases are running.
 Instead of writing system.out.println we can actually print in the log file.
Logger is an in built class of java. It has static method.
TestNG FRAMEWORK:  TestNg framework is more famous in the market. TestNg is something which helps us in building test cases. To run selenium test cases in batches we can use TestNG or optional execution. If we want to run few test cases and skip few tests we can use TestNG tool. Webdriver is the tool that helps to interact with the browser. It will not give the option to run the test cases like TestNG does. TestNG generates reports. 
Build test cases
Batch execution
Optional execution
Reporting
If we want to read data from XLS, XML, Properties we need certain mechanism and to generate good reports along with screenshots along with logs to be generated along with the tests. If we are running 500 tests in an hour we need know what is happening so TestNg logs will be useful. We can have screen shot of the failures.
To do all the above work we need centralised controlled for all the above features. TestNg is similar to Junit but it has better features.  All these frame works reads the data from properties file and call the test cases correspondingly. TestNG has various advanced features than Junit.




















Features of TestNG:
Annotations:  In TestNg there is no main function. It has annotations. Create a class in the project without main method. Inside a class write a method and put @Test and in the error displayed import the TestNg package.
When we runas TestNg this tool generates a report in the TestOutput folder. If we refer the folder we can see all the test case reports.
E.G:
	
	@Test//testcase
	public void doLogin(){
		
           // Inside this we can write webdriver code
		
		System.out.println("Login test execution");
		
	}

Usually tests in TestNg runs in alphabetical order if we do not set priorities. So, we need to set the priorities to run in the serial order. To do that we need to use 

@priority=1 annotation.

@BeforeTest -E.G. open the browser using selenium – This will be run once before the start

@AfterTest E.G. close the browser in using selenium – This will be run after the start. Before test and after test can be kept anywhere in the program.

@BeforeMethod : This annotation runs after every test//This will be used more and this will be executed after each and every test .i.e before test and after test.


@AfterMethod: This annotation runs after every test//This will be used more and this will be executed after each and every test .i.e. before test and after test.

If we write be or fe  ctrl + spacebar we get all the annotations.

When we are running tests in grid we have to run tests in multiple instances. Hub has 100 test cases which has to be run parallelly. 

E.G. There are 5 tests running in parallel on five nodes, hub will check for any of the test execution is completed on one of the nodes, and allocate another test to be run. When the test case is executed on a particular node the browser should be closed. Then only new test will be send to that node.  So in Grid it is mandatory to close the browser after the test case been executed. 

After method will be used to close or quit the browser.

@BeforeSuite: We will have many test suites, under one test suite we have multiple test cases. 
E.G. we have many java files and every java file will have many test methods inside and we can keep all of them in one suite. Before executing the test cases if we want to do some thing that will happen before suite.

@AfterSuite:  If we want something to be done after the test execution is complete we use aftersuite.

To find out how many annotations are available in the TestNg click on project new > other > select Test NG folder.

Mainly we use above mentioned annotations and also @DataProvider.

@Data provider helps to parametrize test cases.

How to skip testcase:
We can use “throw new skip exception” method to skip the tests. Sometimes if we use this method there will be some dependent tests which require addressing. E.G. If login tests are skipped the other dependant tests we have to write method like below
@Test(priority=2,dependsonMethods={“loginTest”} and if we want multiple tests to skip and make dependency on login test we can write method as follows:

@Test(priority=3dependsonMethods={“loginTest”, “passwordchange”,”logout”}) Then all the three tests will be skipped. If login test is not skipped then all the tests will be executed.

Assertions/Reporting failures:

If we want to compare actual results we use assertions:

Import org.testng.annotation.Test;
import org.testng.assert;

The method used to do assertions is assert.assertEquals(actual,expected); we need to keep actual title and expected title in brackets. This method compares both the values and if it equal it will pass the test case. If they are equal the test case will be passed. Below test will fail.

public void doRegisterTest() {
		
		String expectedTitle = "xxxxx";
		String actualtitle =  "yyyyy";
		
		Assert.assertEquals(actualtitle, expectedTitle);
	}
	

There is one more method as Assert.assertTrue(condition,”message”); 
Assert.assertTrue(2>1,”Error message”); This will pass the test as the condition is true. 

We will use this when we try to find the elements in selenium
E.G: Assert.assertTrue(isElementPresent(by xpath or css, “ element not found”);

This method will return true or false. If the element is present it will return true.Else if the element is not present it will throw false. In that case, we can throw the error message. By writing message inside the quotes.

	public void doRegisterTest() {
		
		String expectedTitle = "xxxxx";
		String actualtitle =  "xxxxx";
		
		System.out.println("A");
		
		Assert.assertEquals(actualtitle, expectedTitle);
		
		System.out.println("B");

If the assertion pass both A and B gets printed the test pass. If the assertion fails the control will stop on ‘A’ and the program will stop in between. Sometimes we do not want the program to stop on that test and continue. In real time when the title of the page is not present we do not want tests to stop as it is not serious error. 

There are 2 types of errors:

Critical- Stop/Failure
Not critical- failure-  continue-softAssertions

Assert will stop the program from continue. So, we need an option to continue even though multiple errors are present in tests. This can be done using SoftAssert class from TestNg tool. This will solve the issue.

SoftAssert can report multiple errors. When we create an object of soft assertions e.g. SoftAssert = new softAssert(); we need to write softAssert.assertAll();  at the end of the program after writing the webdriver code.

Sometimes we can deliberately fail the test cases as we know the functionality is still in development. We can use the following command Assert.fail(“error message”); 

How to parameterize test case: Parameterizing test cases means executing multiple tests with one set of data.
To parameterize test we use an annotation called @DataProvider.

We need to create a separate java class called object array. This object array holds any data type e.g. String, int, double, Boolean. Etc. as below. When we are working in selenium we keep all the data in object array. 

Object[] obj = new Object[5];
  obj[0]= 337545454;
  obj[1]= "ddfdsf";
  obj[2]=33.3;
  obj[3]= false;

We will make a twodimensional object array in the test to hold the test data to run multiple iterations.
Public Object[][] getData(){
}

 This array has various rows and columns. The number of rows in two dimensional array represents the number of times the tests has to be ran. Each row will hold the data for the execution of one iteration. 

E.G. The number of rows represents the number of times the tests has to be run and the columns represent the number parameters the tests has to be run. Every cell will have index.

User one 0,0-index	Password1 0,1-index	Mozilla	Phone
User two 1,0-index	Password2  1,1-index	Chrome	Phone
User three 2,0-index	Password3   2,1-index	Ie11	Phone
			

@Test(dataProvider = "getData")//2nd This is important to get the data defined below.
public void doLoginTest(//3rd 
		
		String Username, 
		String password, 
		String expRes,
		String browser,
		int phone
		
		){
	
}

	

@DataProvider

public Object[][]getData(){
	Object[][] data = new Object[3][5];//ist
	
	
	//1st row
	data[0][0]="U1";
	data[0][1]="P1";
	data[0][2]="Pass";
	data[0][3]="Mozilla";
	data[0][4]=12345;


Instead of keeping all the data in the same class, we can create a separate class E.G. Data_Provider and call the data in to the class E.G. Registration. This will also be useful if many test cases want to use the same data. We need to make  data provider class as static to enable it for all the tests. 

E.G: 

@DataProvider(name = )
public static Object[][] getData(){
	
		Object data [] [] = new Object [2] [3];
		
		
		data[0][0] = "U1";
		data[0][1] = "P1";
		data [0][2]="xyz@gmail.com";
	
		data[1][0]= "U2";
		data[1][1]= "p2";
		data[1][2]="abc@gmail.com";
		
		return data;


In the Regtestclass we have to give following details:

public class RegTest {
	@Test(dataProviderClass=Data_Provider.class, dataProvider= "regTestDataProvider")

Similarly, in dataprovider class we need to give the following details of the test class.

@DataProvider(name=”regTestDataProvider”)

Multiple tests can have same data or different data.
Batch running tests in TestNg: To batch run all the class file , we need TestNg.xml and define the package name followed by the class name should be the exact name as follows E.G. testcases.Applictaiontest,
Testcases.logintest, testcases.regtest etc.  Test name can be anything but the class name should be exactly the same as below. Make sure we are closing the tags correctly. Now you can run testing.suite. It will run all the tests.

<test name = “logintest” allow-return-values=”true”>
<classes>
<class name = “testcases.Applicationtest”/>

In the xml file we have to mention parallel = “tests”  test to run all the tests at a time in a single machine. If you want to run tests in multiple machines we use test grid. TestNg will send code to grid to run tests parallelly. 


Advantages of TestNg over Junit: TestNg is better than Junit. It has better support for parallel execution of test cases. It has a better reporting, XSLT reports. 


What is Ant: This is primarily a build and compile tool. ANT is something similar to eclipse that runs the programs using command prompt as eclipse uses user interface. Sometimes you need to run the code from command prompt when we do not have user interface, and we have unix or shell system. To build a BAT file (exe ) file and run in Jenkins.

Listeners:   In plain language this will look in to the code execution and if an event has to be fired it will be done using listeners. In case of Failed, skipped or passed test cases listeners will be fired.

We can create a listeners class before test case execution. After all test case execution we can call listener class. We use test listeners adapter class from TestNg is used.

Testlistener class should be extended and the default methods can be overridden in child class.

We need to have testing listener xml to be copied inside the package. 

If we use this listeners class we do not have to write @Aftermethod. We will write custom listeners and create an xml to link. This will automatically generate the results of each test case success or failure.

Maven-TestNg project:  Maven server automatically configures TestNg using the dependency.

Maven commands:

mvn archetype:generate
mvn eclipse:eclipse
generate M2_Repo var
mvn compile
mvn eclipse:eclipse

mvn surefire-report:report
mvn site

















Selenium WebDriver: Module-11:


Webdriver is an interface. Webdriver works in multiple browsers, firefox, chrome, ie, safari,opera. Firefox driver is an inbuilt class in selenium.

Selenium commands can be seen in selenium website in the below link:

http://seleniumhq.github.io/selenium/docs/api/java/index.html







Drivers- Firefox-Chrome-IE:

we need to import chrome driver from selenium website, download and run .exe file and save in local machine in any of the driver. The path should be defined in the java class. E.G:

System.setProperty("webdriver.chrome.driver",D:\\chromedriver\\chromedriver.exe");
		ChromeDriver cd = new ChromeDriver();
		cd.get("https://www.google.co.uk");
		cd.close();

If we get any port exceptions like 1.127.. etc we need to downgrade the firefox version.  All the time move back one versions down and select never update the version in firefox.

Similarly, we can download IE version exe file and give the path as above. 

Safari and opera are not widely used due to issues it create on multiple window handling etc..

Remote Web driver: This is used to run on grid, to run test cases on multiple instances.

We can create objects of firefox driver. 

FirefoxDriver d = new FirefoxDriver();

We can also write in the following way. As the webdriver is the interface and firefox driver is the implementing class.

WebDriver d = new FirefoxDriver();
WebDriver d1 = new ChromeDriver();
	    d1 = new FirefoxDriver(); ///As we are implementing interface of webdriver, the reference remains same and we can point any object to that reference

Here webdriver is the interface and we are referencing webdriver to FirefoxDriver.  So we can declare driver as null.

In the class as below.

WebDriver driver = null; That means driver is not pointing to anywhere although it is there. Based on our choice we can point the chrome driver, firefox driver, ie dirver.

Concept of firefox profile: This is not working selenium 3.0 version. Some times we may need to configure the connection settings and use automatic prox configuration URL and set the URL. You can ask the firefox to run only on the profile in which proxy URL is set.

Also, sometimes the browser having various plugins and we need profile to run. As firefox clears cache and creates its own profile so as test specifically on some profiles we need the above settings to be done.

driver.get("http://gmail.com");
driver.quit();//end selenium session + close all browsers in the current session
driver.close():// close browser – currently focused window

Importing Webdriver documentation to eclipse: Go to project properties and select one of selenium jars and add the URL by removing slash.

Search using the following term in google: how to add selenium documentation url in eclipse

Webdriver Desired Capabilities Class:
This will be used while using selenium grid. This tells selenium under which circumstances and capabilities the browser should run.  This is an inbuilt class in java. Example:

DesiredCapabilities cap = new DesiredCapabilities();
Cap.setBrowserName(“Mozilla”);
Cap.serJavascriptEnable(true);
Cap.setCapability(CapabilityType.PlATFORM, Platform.WINDOWS);

Capabilities object also helps in setting up proxy setting in a browser with webdriver. This can be done by creating firefox profile or by using capabilities object.  There is an inbuilt class in java called ‘proxy’.

Import it from selenium api.  We can write create and write program as below. 

Proxy p = new Proxy();
p.setProxyAutoconfigUrl(“http://someproxyserver.com”);

E.G: A proxy server is a computer that offers a computer network service to allow clients to make indirect network connections to other network services. A client connects to the proxy server, then requests a connection, file, or other resource available on a different server.















Module-12: 

This module is about identifying elements in the any webpage. If we take any webpage we can see button, drop downs, text, link and all these are called objects. Anything including a webpage is called an object. We will identify the objects and interact with the objects. E.G. If we want to click on a link we can have to identify and interact with it. There are many identifying strategies and mechanisms which we can use.

It will be easy to identify elements in mozilla by using firebug. Find an add ‘Firebug’

HTML is a combination of tag names and attributes. The combination of tag names and attributes we will identify element on the webpage. 

Every element has a tag name and set of attributes associated to it. 

In chrome we use chrome inspector works like firebug. Right click and inspect element.  In IE using F12. Use the pin element in the corner. It does not matter if we identify the elements in firefox or chrome or IE. The elements comes from  server. So, any element identified in firefox will be same as chrome or IE. 


Inspecting Elements in a webpage:

Text Fiels:
All the text fields on all the webpages will have tag name as input.

Button
Button also has the tag name input, but there will be type=submit. Type is mandatory for all the buttons. 

Check box:
 The tag name is also input and type attribute is mandatory 

Radio button: The tag name for radio button is also input. The type attribute ‘Radio’ is mandatory 

Link:  All the links in the webpage has a tag name ‘a’ E.G: forgotten password link and it will have an attribute  called href. This href tag will point towards the url or point towards the action which will be fired when we actually click on the link.

Images: All the image have tag name ‘img’. It will have an attribute called ‘src’ and this source from where the image is loading.

Dropdown: This will have a tag name ‘select’. There is no mandatory attribute, under the select attribute tag, there will be multiple options tag and each option will denote the option where it will have each drop down.

Text: This cannot be categorised to any tag. Sometimes it will have div, span, p,h1,h2 etc. 


Optional attributes: id, name,class. Generally id or name is unique, if any attribute has id or name there will be no tag having the same id or name. Class attribute will not be unique. Some buttons having the same look and feel class name will be used. E.G: Buy now button on ecom website.  All the buttons comes in a same class.

Various locator’s strategies:  

http://seleniumhq.github.io/selenium/docs/api/java/index.html

Click on Webelement from the left pane, it explains all the tag details. If we use any element locators by.id, by.css, by.xpath. Web driver will find the first element in the given page although it has the same id’s. If the developer gives the element name as same on the webpage.  When selenium start scanning the page it starts from top left side and goes to the right side, hence the first element will be identified.  If the multiple elements have the same id’s we have request the developer to give an unique id. 

Find element method returns WebElement object reference. Technically webelement is an interface. It represents any element in the webpage. E.G: Input field, Button, Radio buttons, Checkbox, Link, Images, Dropdown, Text. Etc. It has methods like click, get the size, get the location and the methods can be fired on any element of the page.  


Driver.Send keys method-  will send enter the text
Driver.get method- will get the url
Driver. Close- will close the current browser
Driver.mange().window().maximise(); - This will maximise the window.



WebElement emailField = driver.findElement(By.id)(“Email”));
emailField.clear(); - This will clear data in the field
emailField.getlocation().x- This will get x coordinates
emailField.getlocation().y- This will get y coordinates

WebElement nextbutton = driver.findElement(By.name)(element));
nextbutton.click();
Everyelement is generalised in to webelements. Instead of writing in 2 lines we can write the code in one line as well.
driver.findElement(By.id(“Email”)).sendkeys(“xxx”);

If “ID” or “NAME” are present they are best to identify them, otherwise CSS or XPATH. 

What is XPATH?

Xpath is an address of an element in the webpage. XPATH identifies the element and they are 2 types. 
Complete or absolute 

Complete XPath: 

If we are finding a text from webpage and that text page is the second line in the page the complete xpath will be written in the following way.

html/body/div/div[2]/div[1]/h1

The reason for selecting div[2] the element of interest is inside that tag. And the div[1] is the first one inside the div[2] and h1 is the text we are interested in. This is called complete xpath.

Firepath helps in identifying the xpath’s easily. If we use complete xpath there are some disadvantages. If the developer changes any of the coordinates it will have impact on other areas as well. Although complete xpath is very accurate and little risky. If something changes everything changes.

Partial XPATH:

So, use partial xpath. It will always start with //tagname[@attribute=’value’]. From firepath uncheck ‘Generate Absolute Xpath’. It will give the option of partial xpath

.//*[@id='Email']

We can write in the following way: //input[@id='Email'].

//* This means we get all the xpaths

In the firepath we get .// in the beginning. Do not use dot. It should be written in the following way and define tag name as input.      //input[@id='Email'] . If we put the tag name we are little more precise. 

If the firepath is unable to find an id from html, it will give us complete xpath option. 

Custom Partial xpath:  We can make custom xpaths as follows.

Custom partial xpaths

.//*[@id='Email']
//*[name='Email']
//*[placeholder = 'Enter your Email']
//div[@class='Banner']/h1
//div[@class='main content clearfix']/div[1]h1
//div[@class='main content clearfix']/div[@class ='Banner']h1
//input[@id='Email']
//h1  - if there is only one h1 header in the page we can also write custom xpath like that


CSS selector: - This also works in similar to xpath. But there is no slash and @ symbol in css selector. We can make custom elements as follows for the Email field in gmail. We should be little careful in uppercase and lower case and there is no ‘ @ ‘ sign in CSS selector.


*[name='Email']
input[name='Email']
input[id='Email']
input[@placeholder='Enter your email']
input[name='Email'][id='Email'][@placeholder='Enter your email']

For the text it will be as follows:

div[@class=’Banner’] h1   instead of slash here before h1 we will give a blank space

E.G:

String res= driver.findElement(By.cssSelector("div[class='banner'] h1")).getText();
System.out.println(res);

driver.findElement(By.cssSelector("*[name='Email']")).sendKeys("hello");
		 driver.findElement(By.cssSelector("input[id='Email]")).sendKeys("hello");
		 driver.findElement(By.cssSelector("#Email")).sendKeys("hello"); //instead of input id we can write #
		
There are three signs in CSS selector:   Sometimes the attributes may be constantly varying 
The following are three selectors   ^  $   * we use to identify elements which are constantly changing. They are useful in dynamically copy the elements from the page.

In the below example if we write css selector, if we use ^ that means whose id ^ - starts with
 

driver.findElement(By.cssSelector("input[id^='Ema’]")).sendKeys("hello");

 ^ - starts with
 $ - ends with
 * - contains
	
//Ema21323233 - starting part is constant, ending part is different
		 driver.findElement(By.cssSelector("input[id^='Ema']")).sendKeys("hello");

//767676Email   - starting part is different, ending part is constant
		 driver.findElement(By.cssSelector("input[id$='ail']")).sendKeys("hello");
	    
		 
//64565464Email524543543 -innerpart is constant
		 driver.findElement(By.cssSelector("input[id$='ail']")).sendKeys("hello");

contain * can be used in all the above three cases. 










Module-13:

Type = “.send keys” will send the keys to the input field
Clear = “.clear” will clear the text from the input field
Read = .get attribute will get the input text value in the field 
Get attribute method is a very important method, it will get the any attribute of the element. This can be used to confirm whether the radio button is checked, option is checked, dropdown selection is made, to verify input text is entered. It can be used many ways. 

Note: 
.getText will get the visible text not the input text from the input fields.

Links:  How to work with links?

To click on link’s on the header, or categories we can use link text method in selenium. We can also use partial link text method. 
But partial link text is case sensitive, if we are taking partial link text as a element this should exactly copied in the code. Also, if the 2 links has the same text, the one which is detected in the first will be considered as partial link text. 

To know which url link we are clicking, we can find by using “href” attribute in html through firebug. If we can identify on which “URL” we are clicking. Sometimes if we want find the URL we use “href”.

String url = driver.findElement(By.xpath("//a[text()='News']")).getAttribute("href");
System.out.println(url);

We can also use css selector to find the links in the page. We have to use ‘:nth-child(3) a”  to identify the number of element to be found in the page.
driver.findElement(By.cssSelector(“div[id=’orb-nav-links’] ul li:nth-child(3) a”).getText();


Driver.findelement instantly finds elements on the page. If it is not we get element not founf exception. To avoid that issue we use implicit wait method. 

Also, sometimes the elements take time to load on the page. In that instance, we use implicit wait method. 


Driver.manger().timeouts().implicitlywait(10,Timeout.Seconds);

This is the global wait setting, we have to declare at the beginning after maximizing the window. If we declare in the beginning this allows system to wait synchronising for 10 seconds after every element found. This will be applicable to all driver . find element commands. 

Wherever we write driver.findelement,  selenium will wait maximum for 10 seconds till it finds the element or throws an exception. It is a kind of dynamic wait. 

Extracting more than one object from the page: 

Sometimes we have to extract all the links and print the name of the links. For that we have to know ‘List’. It is a dynamically growing data structure.  We need to import list from java.util 


List is an interface and Arraylist is the class implementing the list. 

E.G: 
List <String> l = new ArrayList<String>();
l.add(“table”);
l.add(“chair”);


In selenium webelement is an interface and we can import webelement interface.  


To find all the links in the webpage e.g. BBC instead of writing driver.findelement we write driver.findelements 

     WebElement fifthLink = allLinks.get(4);
	     System.out.println(fifthLink.getText());
	     //fifthLink.click();
	     
	     for(int i=0; i<allLinks.size();i++){
	    	 System.out.println(allLinks.get(i).getText());

// To print all the elements in webpage

Sometimes all the elements will not be printed because they might be hidden or images. So to know if the element is visible to the human eye or not we use the method called isDisplayed.

 
for(inti=0;i<allLinks.size();i++){System.out.println(allLinks.get(i).getText()+"----"+allLinks.get(i).isDisplayed());

This will print the text of every elements and visibility status with either true or false. We can not ask selenium to directly click on the link  or sub menus we have to make them visible and then click. For example.

After clicking on the link put some wait time for the link to open and check using the method isvisible is true and then click on it.


How to extract certain objects on the webpage:
If we do not want all the links in the webpage, First, we should get the outer box of left nav and all the links inside the left nav. 



	WebDriver driver = new FirefoxDriver();
		driver.manage().window().maximize();
		driver.manage().timeouts().implicitlyWait(20,TimeUnit.SECONDS);
		driver.get("http://shopping.rediff.com/?sc_cid=ushome_icon");
		WebElement box =   driver.findElement(By.xpath(".//*[@id='popular_cat']"));
		List<WebElement>links = box.findElements(By.tagName("a"));
		System.out.println("Total links -> "+links.size());
		
		for(int i=0; i< links.size();i++){
			System.out.println(links.get(i).getText());
			links.get(i).click();
			System.out.println(driver.getTitle());
			driver.get("http://shopping.rediff.com/?sc_cid=ushome_icon");

if we run the above code, We get stale element reference exception. 


What is stale element reference exception?

The stale element reference exception occurs when selenium has to click back on the new link. Selenium will not cache history to click back again on the element. To avoid that caching issue we can write the code in a below by dividing the xpath in to two parts. 

	public static void main(String[] args) {
		
		WebDriver driver = new FirefoxDriver();
		driver.manage().window().maximize();
		driver.manage().timeouts().implicitlyWait(20,TimeUnit.SECONDS);
		driver.get("http://shopping.rediff.com/?sc_cid=ushome_icon");
		
		String part1 = ".//*[@id='popular_cat']/h3[";
		String part2 = "]/a";

	   for(int i=1;i<=14;i++){
		   String text = driver.findElement(By.xpath(part1+i+part2)).getText();
		   System.out.println(text);
		   driver.findElement(By.xpath(part1+i+part2)).click();
		   System.out.println(driver.getTitle());
			driver.get("http://shopping.rediff.com/?sc_cid=ushome_icon");


Also, sometimes we may need to click on browser back button instead of looping in the same page. In that instance instead of driver.get we can write driver.navigate.to method to navigate to a particular page.

If we want to navigate back to the page and to forward we have to write the methods in a below way.

driver.navigate.back and for forward driver.navigateforward 


driver.navigate().to (“https://www.google.com”);
driver.navigate().back();
driver.navigate().forward();


Sometimes the number of links will be changed, so instead of using for loop we should use while loop.

In debug Mode: 
F6 will run the program line by line
F8 will run the program in normal mode
F5 will go to in the method where the break point is kept

XPath is not unique to a single element. Multiple elements may have same xpath. 

Finding Response Headers/Response code:

There are various a response codes after firing requests. 

https://en.wikipedia.org/wiki/List_of_HTTP_status_codes

Most of the time we testers should look for 200 OK standard response for successful HTTP requests. In selenium when we click on the link we can identify what was the response code received. 

Example code for gmail:

public class Gmail {

	public static void main(String[] args) {
		//type,clear,read
		
		WebDriver driver = new FirefoxDriver();
		driver.manage().window().maximize();
	
		boolean result = getResponseCode("http://gmail.com");
		System.out.println(result);
		
	driver.get("http://gmail.com");
		driver.findElement(By.id("Email")).sendKeys("sravuri");
		String text = driver.findElement(By.id("Email")).getText();

public static boolean getResponseCode(String url){
   	
   		 
   		 int resp_code = 0;
			try {
				resp_code = Request.Get(url).execute().returnResponse().getStatusLine()
						 .getStatusCode();
				 System.out.println("Reponse code for URL" + url +" is -> "+resp_code);
				 
			} catch (Exception e) {
				
				e.printStackTrace();
			}
   		
   		     
         if(resp_code== 200)
          return true;
          else
   	   return false;
   	
   	 }
   	

How to manage a dropdown list:

Dropdown list will always be a select button. We will be selecting, counting, printing and probably find the selected element from the dropdown 

We can use send keys method to select a value from the list of the options from the dropdown. To count how many how many options available in the dropdown. We can find by the by tag name option. 

Second way:

There is an “select” inbuild class in selenium api. Using this class we can create an object as follows:  

Select s = new Select(dropList);

Note: Captcha cannot be automated, this is to prevent automation tools to access captcha.

https://seleniumhq.github.io/selenium/docs/api/java/org/openqa/selenium/support/ui/Select.html


Managing radio buttons and Checkboxes: 

E.G: http://www.echoecho.com/htmlforms10.htm

We have to find the default checked status of the radio buttons through firebug. Usually radio buttons come as a group. Check boxes as well behave in a same way. But in check boxes we select multiple check boxes options at the same time.

	driver.navigate().to("http://www.echoecho.com/htmlforms10.htm"); 
List <WebElement>allRadios=    driver.findElements(By.name("group1"));
		System.out.println("Total -"  + allRadios.size());
		System.out.println(allRadios.get(0).getAttribute("checked"));
		System.out.println(allRadios.get(1).getAttribute("checked"));
		System.out.println(allRadios.get(2).getAttribute("checked"));
		
		allRadios.get(0).click();
		System.out.println("----------------");
		System.out.println(allRadios.get(0).getAttribute("checked"));
		System.out.println(allRadios.get(1).getAttribute("checked"));
		System.out.println(allRadios.get(2).getAttribute("checked"));
	}





Taking screenshots of the webpage: 
To take a screenshot we have to import a file from selenium. And use it. 

E.G: 
File scrFile = ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
FileUtils.copyFile(scrFile, new File ("D:\\xyz.jpg"));
		

C:\testing\Selenium_Pack_Nov\Selenium_Pack_Nov\code












































Module-14

Implicit wait: 

The below is the default waiting time in which selenium wait to find the element. If the element is found selenium will use it and move forward. Otherwise it will throw and exception. If this is declared below the driver.manage().window().maximize(); it will be applicable to all the elements.

driver.manage().timeouts().implicitlywait(20,TimeUnit.SECONDS)


Explicit wait:

Sometimes the time required to find the element will be more due to loading or searching window. 

Explicit waits are implemented by 2 classes in selenium. 

WebDriver wait- This is most widely used class 
Fluent wait- Webdriver wait class extends the fluent wait. This is not preferred. 

We can keep the condition for that we create a webdriver wait class as follows.

WebDriverwait wait = new WebDriverWait(driver,40);
Wait.until(ExpectedConditions.visibilityofElementPresent)By.css

Here expected conditions is also a class. ExpectedCondition interface has many in built method. There are many inbuilt methods in expected conditions class. In general we use the above the class. For more classes refer to the below documentation.
https://seleniumhq.github.io/selenium/docs/api/java/org/openqa/selenium/support/ui/Select.html

Fluent Wait : The webdriver wait class extends fluent wait. Most of the times implicit wait will work. In case implicit wait time is not sufficient we use explicit wait.

FluentWait<WebDriver> fwait = new FluentWait<WebDriver>(driver);
		fwait.withTimeout(5, TimeUnit.SECONDS);
		fwait.pollingEvery(1, TimeUnit.SECONDS);//speed
		fwait.ignoring(NoSuchElementException.class);
		fwait.until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//span[@class='fIL city_name]")));

Page Timeout: At times pages take time to load while navigating next page. To avoid that issue we can specify page load timeout in the global timeouts itself. The method can be written below the implicit wait as follows.

driver.manage().timeouts().implicitlyWait(20,TimeUnit.SECONDS);

driver.manage().timeouts().pageLoadTimeout(10, TimeUnit.SECONDS);


As per the above method the page load should happen in 10 seconds otherwise timeout exception will come.

Managing Ajax based components:

Most of the times we should use explicit wait as the page never refreshes but content changes in the first or second page. 

Most of the implicit wait will do. Only if you want little longer we can use explicit wait.


Concept of Set Interface in java:

This is used for managing different windows. 

Set s = new HashSet(); 

Here Set is an interface and HashSet is implementing the interface. We need to import java.util. When we have a different windows in selenium like clicking on the link opens a new tab, new pop up window or alert window. Every window in selenium has a unique id and that ‘ID’ is stored in ‘Set’ by selenium. 

For that we need to understand the concept of ‘Set’. It is similar to the list but different in nature. Set will not accept the duplicate elements. So set will be used for pop up or window management. 
The pop window will have new id and the main window will have a new id. More over there will be no index method. 

There is no get method in set. To retrieve items from ‘Set’ we use Iterator. All the Set objects should be from java.util.

Iterator<String> it = s.iterator(); This will iterate over elements over set. 
System.out.println(it.next)); // This will do 2 things, it moves to the new element and also pop out the id of that element.

If we print it will not follow the order, so for that we need to use while loop and “hasNext”  method. This hasNext will tell you whether the next element is present or not. When it reaches the last element and return false. Hasnext will have Boolean data type and moves out to the next element and pop out the value. 

driver.getwindowhandles command in selenium will get all the windowsIds by the selenium in the current session. Some windows which are opened previously will not be taken in to consideration. Only the current session windows id’s will be retrieved. 

            Set<String> windowIds = driver.getWindowHandles();
System.out.println("Total windows opened-> "+     windowIds.size());
		Iterator<String> it = windowIds.iterator();
		System.out.println(it.next());

The window id’s are dynamic in nature. Every time we run the code we get a different window id’s . 

By Default the control will be on main window. To get the control we need to get the id of the window and switch the control. 

As discussed above the set will not execute in an order. But getwindowhandles method in selenium brings the id’s in an order. Getwindowhandles methods prints windows which are opened first. E.G: Main window will be printed first and second pop window will be printed next.

If we want to switch to pop up window we can use driver.switchTo method and add the id. If we want to send data or select a check box to that window, we can do that using the find elements keys. 

A new tab will also consider as a new window, and we get a separate window. So, we need to close the window.

Popup windows- These can be managed by getting window ids, using getwindow handles.

Alert Boxes- When we click on wrong action, alert box comes up. We cannot manage it directly with xpath. This should be dealt separately.

Light boxes – We can handle directly as a normal window without using get window handles method. Light box becomes main window. In light box the window behind the screen fades out. E.G: Add car window in audi site.

Unpredictable popups:

Sometimes pop ups appear on page refresh this is unpredictable scenario. How to check and close if the pop up is present in the page. We need to write if condition and use window handles method as follows.


	Set<String> windowIds = driver.getWindowHandles();
		if(windowIds.size()== 2){//present
			//iterator and close/work
		}else{
			System.out.println("Not present");
		}






How to test HTTPS websites with certificate errors:

Sometimes we get the connection is not private etc. Different browser present in a different way. We can manage by creating a firefox profile. In chrome it is handled by default. In IE browser there are certificate errors 


            FirefoxProfile prof = new FirefoxProfile();
		prof.setAcceptUntrustedCertificates(true);
		prof.setAssumeUntrustedCertificateIssuer(true)



In case of IE we need to use the below command:  

driver.navigate().to("javascript:document.getElementById('overrideink').click()");







































Module-24:
		
Cucumber – BDD

Cucumber is one of the tools which implements BDD. Fitnesse is another tool which implements BDD.  
As cucumber has its own POM dependencies and we can download Cucumber jar files with the help of POM using Maven. 


We write test case in a feature files. We write test cases in plain English. 

To know more about cucumber use the below link. 

https://cukes.info

http://toolsqa.com/cucumber/download-cucumber-jvm-eclipse/

https://search.maven.org

Scenario:
Given 
When 
Then 
And 
But

How java understand this is we need to create a step definition. It is not necessary to have the same line as in feature file in step definition. To join and run cucumber and step definition we need a runner class in between. Runner class example.

Runner class example:

package com.learning.cucumber;

import org.junit.runner.RunWith;

import cucumber.api.CucumberOptions;
import cucumber.api.junit.Cucumber;

// runner class

@RunWith(Cucumber.class)


// The below plugin code will generate a cucumber html report.

@CucumberOptions( plugin = {"pretty", "html:output/cucumber-htmlreport","json:target/cucumber-report.json"})

public class HolyITPeople {
	
}

Feature File: 

Given I am a bad tester
When I go to work
Then I mess it
And My boss fires me
But The developer likes me


Scenario-2: I am a good tester
Given I am a good tester
When I go to work
Then I complete it
And My boss salutes me
But The developer hates me


In the below step definition we do not have to write the steps again, we use regular expressions to match the 1st scenario wording with second scenario.


Step Definition:

Example we have to use ^ in the beginning and $ at the end of the value below.

@Given(value = "^I am a bad tester$")
	
	public void Iam_a_bad_tester(){
	 
	 System.out.println("@Given - I am a bad tester");

To match the same characters in the first scenario we can write the following regular expression [a-zA-Z]{1,}  to match the same lines in features. This is called generic annotation. If we follow the below scenario we wrote the regular expression where there is a variation in the step. Regular expression will find any letters in between A to Z alphabets. If anything matches it will execute the code.



@Given("^I am a [a-zA-Z]{1,} tester$")
	
	public void Iam_a_bad_tester(){
	 
	 System.out.println("@Given - I am a bad tester");
		
	}
	
 @When("^I go to work$")
 public void I_go_to_work(){
	 System.out.println("@when - I go to work");
	 
 }
	
 
 @Then(value="^I [a-zA-Z]{1,}it$")
 public void I_mess_it(){
	 System.out.println("@Then - I mess it");
 }
  
 
 @And("^My boss [a-zA-Z]{1,} me$")
 public void My_boss_fires_me(){
	 System.out.println("@And - My boss fires me");
 }
 
 
 @But("^The developer [a-zA-Z]{1,} me$")
 public void The_developer_likes_me(){
	 
	 System.out.println("@But - The developer likes me");
 }
 
 


This will print the same values, so to parameterize values we have to use brackets on the steps where the words have to be changed. The method will be same it will be calling again and again. 


@Given("^I am a ([a-zA-Z]{1,}) tester$")//here we have to use brackets
	
	public void Iam_a_bad_tester(String testerType){//we have to put parameters
	 	 
	 System.out.println("@Given - I am a "+testerType+" tester");



For easily readability and understanding we keep parameterised values in “” as below

Given I am a “bad” tester
When I go to work
Then I mess it
And My boss fires me
But The developer likes me


Scenario-2: I am a “good” tester
Given I am a good tester
When I go to work
Then I complete it
And My boss salutes me
But The developer hates me

We should generally keep feature files in a resource folder by creating a separate package.
E.G. com.learning.cucumber.resource

Datatable in cucumber: 

https://www.tutorialspoint.com/cucumber/cucumber_data_tables.htm

To input any data in between any steps we use data table. We need to import data table class. 
To incorporate some data in between the steps. We can use data table class in step definition.
Example: 
Given I am a “<TesterType>” tester
|Industry        | Country|
|IT                    | India|
|Automobile| Germany |
Cucumber reads the above data and pass over complete data to step definition in one go. We ned to import data table class from cucumber. 
public void Iam_a_bad_tester(String testerType, DataTable table){
List<Map<String,String>> data = table.asMaps();
The above method will return all the data. The list class should be imported from java util.
This list will hold complete data. It will have index as Arraylist. 
Build using ANT:
We can run using runner class as well. If we delete runner class as well we can run using ANT in command prompt using Ant tool. Follow the below steps.
Install ANT in any of your drive in local machine. Copy the build .xml file in the project and change the configurations. In command navigate to location and use ant_compile and the build will be successful. There will be a build folder created with java classes.
Location example: C:\Users\satish\workspace\Cucumber_Basics
Ant clean command will clear the build folder. 
Ant compile command will compile the project
Ant runcukes will build the and generate application log if we have application log 

With the help of tags in xml we can define which scenarios we want to execute. 
E.G. <arg value="--tags"/>
    <arg value="@tester"/>
 
Cucumber HTML reports and Junit reports are seen under the target folder. 

How to use Assertions to report failure:
We use the same assertions in junit. Assert .assert equals. Go through module 8.



























Module-43

Continuous Integration using Jenkins, GIT, GITHUB:
What is continuous integration?
How to integrate with Jenkins: If multiple members of the team works on the same code,  and do some changes in the java file and checks in the code to the server, it work well for the member 1 correctly. But if the member 2 checks in the code and run the build it may fail. This is due to other member 2 may not be aware of the changes made by member 1. To avoid this situation, we need a tool to inform the member of the team that something is wrong in the server with the code checked in. Jenkins is the tool that helps notifying the members of the team about the failures. Jenkins is used for continuous integration.

Jenkins is deployed on a server, it will keep an eye on multiple people checking in and checking out the code. We can run ANT scripts, maven scripts etc.

Issues: Different members in the team can modify the same files in the same time. Some members do not know the build has failed and the members download the code and working on it. Time lapse issues. etc.
To overcome these issues, we use Jenkins for continuous integration where multiple people deploying the code at different times and building the project. Jenkins builds the system as soon as deployment is completed. If the build fails immediate emails will be sent to the people. There will be no time lapse as members receive email notifications immediately. More over members can do the periodical builds.  Builds can be scheduled every hour, day and week.
Jenkins will be in server keep an eye on repository when multiple people checking in the code To download Jenkins use the below link:
https://wiki.jenkins.io/display/JENKINS/Installing+jenkins+as+a+windows+service
 https://updates.jenkins-ci.org/download/war/
copy in any drive e.g. create a folder paste the .warfile
Now open the command prompt and enter drive name. E.G. C:
This will navigate to d drive and in the drive paste war file path E.G. C\Users\satish\warfile and enter the following command. Java -jar Jenkins.war
Wait for the following message to be seen in the command prompt :
INFO: Jenkins is fully up and running
Now go to the browser and enter localhost:8080 and run.
It will ask for initial admin password, enter the one which is saved in the following location. Follow the instructions on the screen.
C:\Users\satish\.jenkins\secrets\initialAdminPassword
Once after logging in jenkins enter the project name as My project -1 in general tab. In build triggers tab go to build column and click on small tile and select execute window batch command and enter echo %time% (this gives current time in if we enter the command)

To get the emails triggered on build failure navigate to manage Jenkins and go to the bottom and enter in the email notification field enter smtp.gmail.com and select use smtp authentication. Enter user name and password of the user.

Select ssl checkbox Enter smptp port number for gmail as 465 and in the reply to address field enter the address where the notifications has to be sent.

Select the check box test configuration and enter the email address to sent a test email.

0-59/1 * * * *
To stop the build to run periodically, click on project link and select configure and in the source code management tab, uncheck build periodically check box.
Username-sravuri
Password-divyab23

http://www.360logica.com/blog/email-notification-in-jenkins/
Also in gmail enable low secure apps to access. 

GIT:  https://www.youtube.com/watch?v=-U-eUHI6euM
GIT- VCS – Version control system. E.G. We have a file and want to do some changes in the file. We want to track and maintain all the changes made to that file. We can use some version control system which will check all the changes in the file and it will maintain all the version history. We can go back and see all the changes made in a file. In the same way GIT is also a version control system.
When we are working particular project, we want all the source code files and folders should be control by versions. 
In simple words to track files/folders we use GIT version control system.
To collaborate in teams. When multiple team members are working on the same project or source code version control system will be very useful. E.G: Person A make changes to the checked out file, and person B make changes to the checked out file. We can use tools like GIT to check the changes made by other team member.

GIT HUB- This is a website to upload your repositories online. 
The advantage of using GIT HUB is – Provides backup, provides visual interface to your repositories. 
It makes collaboration easier. (We can make private or public),

Is GIT != GITHUB   GIT is not related to GITHUB,  GIT is a version control system, GIT HUB is a website where we can put all our repositories.  We can use GIT HUB with any version control system. It can be GIT or some other version control system. In the sameway we can use GIT with any online repository system it can be GIT HUB or bit bucket or anything else. Although many projects use GIT and GIT HUB together. 
A simple work Flow:
There will be a remote repository which will be on remote server and we have a Local repository. We can clone/pull from remote repo and push from local repository.   
We can clone or pull all the repositories or branches of repo to our local machine. We can take or checkout the any repository and create a working copy.  We can do changes offline on a working copy.
Once we do changes we can use ‘add’ command, the add command will put all the changes in the staging area. Then we have to use ‘Commit’ command to do the changes in the local repo. 
The again we have to use ‘push’ command to do the same changes in the remote repository. 


 



There are 2 types of version control system. Centralised and distributed version control system. 
In centralised version control system there is a repository placed on a server and there are different  people with different workstations connected to that single workstation. They make changes and commit it and they can collaborate. There is a disadvantage with that single repository as people have to connect to the repository and has to be online to work on that single copy of repository. Some times anything may go wrong in that single repository as there is no back up for that repository.
In distributed version control. There will be one central repository and there are multiple copies of repositories. Each workstation can connect to their own repository and have their own copies of repositories. One of the main advantage of distributed version control system is that, if anything goes wrong on a central repository, that can be backed up using the individual repositories used by each of the work stations. The other advantage is that we do not have to be online all the time, we can take the copy of the repository work on offline mode. We need internet connection only when we want to push or pull the changes to the central repository. Otherwise we can keep working offline. 
GIT is a Distributed version control system. It is free and open source.






What if we want to execute this ANT or Maven project on a remote machine/ remove server? That’s where GIT comes in to picture. 
GIT and GIT hub are two different words.  
GIT is a repository system 
GIT hub is the server which maintains that repository – It’s a website.
GIT will help us in versioning the code. Multiple people can upload code to the server. GIT servers are paid servers. There can be many GIT servers. GIT is the tool that helps maintaining the version of the code in the server. It will helps to download the code from the server. It helps to create branches or forks. As code will be stored on a repository and there are many repositories (storage locations) on the internet. The most famous one is GIT hub. It is a website called https://github.com
We can create a free account: This is a free server and store all the project directories in that account.
sravuri23
divyab2323
Email: sravuri23@gmail.com
As and when the users check in the code to GIT hub repository, Jenkins will check whether build has failed or not. We need to establish Jenkins and git hub connection. To establish this connection, we need GITHUB plugin inside Jenkins. Also we need to download GIT. We can download and install GIT in the machine. GIT is just a communicator, git on the local machine will interact with GITHUB. If we require to upload or download the code of the project is done using GIT. Basically to download or upload the files starts using GIT. The server is GITHUB.
After installation type GIT and select GIT bash and it opens the command prompt. We have to install GIT plugin inside Jenkins. There are various steps involved.
Go to Jenkins > Click in manage plugins. 
Search for GIT plugin, click on download now and install plugin. 
Use the below link:
http://computercamp-cdwilson-us.tumblr.com/post/48589650930/jenkins-git-clone-via-ssh-on-windows-7-x64




 


 
 






 
 



































Module-23
PAGE OBJECT MODEL WITH PAGE FACTORY
Steps:
•	Goals to be achieved in POM design
•	Where can page object module be used
•	Issues faced in developing page object model
•	Build a maven project
•	Concept of inheritance and encapsulation in java
•	Build page classes

Requirements for Page object model:

•	Create a Maven project
•	Read data from property files
•	Implementing tests and validations
•	Reports XSLT, Extent Reports
•	Logging in reports
•	Screenshots- putting in reports
•	Run project with ANT/Maven/Eclipse
•	Implement GRID- parallel and reports/logs/screenshots
•	Reusability
•	Different Environments
•	Integrate with Jenkins/Schedule tests
•	Emailing reports
•	Easy to change
•	Test controlled from property file
•	Implementing page Factory design pattern
•	Using Inheritance and Encapsulation

Difficulties of POM: 
1)	Same driver has to be shared across all the page classes. 
(To solve this issue, we use page factory design pattern)
2)	Common functions for all the pages
3)	One action taking to multiple pages- multiple return types for a method
4)	Common objects- Top Menu
With the help of object oriented programming, inheritance, encapsulation we can overcome the above difficulties.

Issue-1: To solve the issue same driver to be shared across all the page classes, we use page factory design pattern. It is an inbuilt design pattern inside webdriver API. If we look at the selenium webdriver documentation we can see a class known as page factory.  This class has a static function known as init elements which will create an object of the class (E.G: Registration page, login page etc.)
Pagefactory.initelements
Issue-2:

Issue-3: How do one method returns objects of both the classes. One action will take to multiple pages if use ‘Object’ in the class declaration. ‘Object’ is the super class of all the classes in java. 
Object page = loginPage.doLogin(“satish_ravuri@yahoo.com”, “sadasdsad”);
In the above declaration, we do not know object page is the landing page or login page, we have to use ‘instanceof’ operator to check it.
if(page instanceof LoginPage)
		Assert.fail("Login failed");
		else if (page instanceof LandingPage)
			System.out.println("Logged in successfully");
		LandingPage landingPage=(LandingPage)page;
To convert the page object in to landing page as below we call object casting.
LandingPage landingPage = (LandingPage)page;

Issue- 4: To address this issue we create a package and a base class inside the package, we create commonly used methods inside this class. E.G. verify title, validation methods  to verify text. We extend this base class and use this methods in every page. In this we can reuse all the methods in other class. Moreover, we do not have to declare Public WebDriver driver in every class. If we declare in base class that can be used in every class.

Inheritance:
In inheritance, one class extends another class. 
E.G: There is a car class and also there is a separate Audi class. When we create an Audi car and use the properties of “car” class e.g. start, stop methods which are common in all car classes.  It means Audi inherits ‘Start’ and ‘Stop’ methods from the parent class ‘Car’.
The relation between car and Audi ‘is a’ relationship.
Whenever there is ‘is a’ relationship, we will be using extends keyword. Here in this example ‘Audi Car’ extends ‘Car’ class. As audi car acquires or inherits features of the Audi class.
Note: If we implement some new methods in Audi car which is a child class and those methods cannot be used in parent ‘Car’ class.
Encapsulation:
In encapsulation, we have object inside an object. If we create a new class called Engine, that means we are saying car “has a Engine”. Whenever there is ‘Has a’ relation that is called encapsulation. 
That means engine is a part of the car which is inside the car. Similarly, car has a name. 
E.G: public class Engine {
	
	String eName;
	
	public void startup(){
	System.out.println("Engine starting");
		//car HAS A Engine
	}

}
In car class we can use encapsulation as follows: We have to give reference as follows:

public class Car {
	
	String eName;
	Engine e;

	public void start(){
		e=new Engine();// Engine is encapsulated inside the car class
		e.startup();
		System.out.println("car starting");

	}
     public void stop(){
    	System.out.println("Car stoping");
    	 
     }
public class AudiCar extends Car {
	
	//Is a relationship
	
	public void openGPS(){
		
	}
}
We can use String eName reference in other TestCar class as follows:
public class TesCar {

	public static void main(String[] args) {
		
		Car c = new Car();
		c.start();
		c.stop();
		
		AudiCar c1 = new AudiCar();
		c1.start();
		c1.stop();
            c1.e.eName = "Engine x"; 
            // here we have accessed Engine class with reference.
            // objects referring to different objects in other instance this is called encapsulation

	}

}
In engine class we declare String= eName. We can access that in the test car class with Audi object reference as below.
This means engine is encapsulated inside the “Car” class.
In test car class, if we observe we have used inheritance where one class acquires the properties of another class.
Also, we have used encapsulation in test car class by using methods of engine class through reference.

How do we use this in page object model:
In the page object model, we create different page classes as follows. 
E.G: LoginPage, AccountSummaryPage, ProductListingPage
This model is more successful in ecommerce websites where the site shares similar pages across all the site. In ecommerce site if we visit any category page, the layout remains same. 
E.G: If we go to accessories category or clothing page the filters, category menu, price filter all remain same, but the product will differ.   

POM
The page object model framework is more successful in websites where we can find
1)	Similar pages - facebook, ebay, ecommerce websites.
If we take ecommerce websites the products in the websites changes, categories change but the structure of the website remain same.  
2)	Suppose, if there are 10 pages in the website we will have one java file per page 

3)	Inheritance and Encapsulation- Page object model concept follows both the encapsulation and inheritance
4)	Data driven – It can read the data from the property file.
5)	This Page object model framework can be implemented using either Junit or TestNg

In this module, we will study the data driven framework following the concept of page object model.

Encapsulation: 

//school IS A institution – Inheritance 
Inheritance is a way in which one class can acquire properties of other class, for example web driver is an interface firefox driver is implementing that web driver interface. It inherits all the properties of web driver and implements it.

//school HAS A room- Encapsulation

Firefox driver implements web driver. Similarly, a class can extend another class. 

Imagine there is an institution class, school, and room classes.

We can create a test class and create room object, school object as follows.

package test.encapsulation;

public class Institution {
		
	public void teach(){
		
	}
}
package test.encapsulation;

public class School extends Institution {
	//school IS A institution – inheritance (is a relationship)
	//school HAS A room- Encapsulation (has a relationship)
  Room r = null;
  
package test.encapsulation;

public class Room {

	public int space;
	
	public void setSpace(int s){
		
		space =s;
		
	}
	
	public int getSpace(){
		
		return space;		
	}
	
	}


package test.encapsulation;
public class Test {
	public static void main(String[] args) {
		
		Room r = new Room();
		r.setSpace(1000);
		School s = new School(r);
		s.teach();
		System.out.println(s.r.getSpace());

//here every school class should have room class inside it.


		
		}
}


Basically, in encapsulation we will have one object inside another object. In inheritance one class extends another class. The complete concept is present on page object model framework.

Example: Homepage has a menu bar, pdp page has a menu bar, account page has a menu bar or footer bar, yourAudi page has the same links as audi store. So we can try and implement using encapsulation.

Every class will have a global object of the webdriver.

WebDriver driver = null;//global object of webdriver.

Encapsulating common features of the pages:

Facebook has log out feature in every page under menu. It is common for all page classes. The scenario is that every top menu page ‘Has a’ logout link.  The relationship is ‘has a’;  and the encapsulated top menu is used in every page class. 

To work this out we create another package and a base page class inside it. As Base Page is a super class for all the classes, we declare webDriver driver in basepage class and use ‘super’ keyword in other classes instead of “this.driver” as they are using base page class features. Similarly, we import Top menu class into basepage and initialise through page factory. 
In this way in profile test we call the log out function and similarly in launch page, login page we can call the logout function which is in top menu. Also, we can use search function, account settings methods declared in top menu class in profiletest.



How to remove the hardcoding of page elements/ use of constants file:

We create new package under main called UTIL and inside it create a new class called FBConstants.java class. Create a chrome driver methods, firefox, webdriver, etc. which will not change constantly

Public class FBConstants {
Public static final String CHROME_DRIVER_EXE = “D:\\chromedriver.exe”;

Here public means this can be accessed from anywhere. Static means using the class name it  can be directly accessed from anywhere. Final means it cannot be changed. 

Implementing Extent Reporting:

To generate reports we require Reportconfig.xml file inside the project. Also we require extent manager.java class is also required to generate reports. Ensure in pom.xml we have dependencies for extent reports. 











































Module25

BUILDING FRAMEWORK WITH CUCUMBER

Create a Maven project in eclipse. If we have maven already installed and build paths are already set click on new and create a maven project. Copy all the dependencies jar in POM.xml

https://mvnrepository.com/artifact/org.seleniumhq.selenium

If we are creating a project through command prompt follow the below instructions.

Navigate to workspace location, copy and paste in CMD.

Enter: mvn archetype:generate

It will download all the dependencies.

It will ask to choose the number, click on enter

It will ask us to define the ‘groupId’ : com.satishautomation.app.salesforce
It will ask us to define the ‘artifactid’:Saleforce-App-project
It will ask for version – just leave it
It will ask for packaging – it will add the same groupid as project, just leave it.

Then press enter ‘y’ 

Build will be successful.

Once the build is successful in the CMD navigate to the project location which is salesforce project is created and copy in cmd.

To import the project in to eclipse enter the following command: mvn eclipse:eclipse. 

All the project jar files and plugins will be downloaded.

Now go to project and click on import the project to eclipse.


There will be two src folders created automatically after the build is successful:
src/main/java
src/test/java

In the src/main/java create a new package and name as ‘pomsalesforcelogin’

To create a cucumber feature files, as per industry standards we have to create a new source folder under the project.

Name the source folder as follows: src/test/resources  
Inside the source folder we should create the same package name same as the one created under the main. ‘pomsaleforcelogin’. Inside the package create a new feature class login.feature.

In the step definition, the following regular expression should be used.

E.G.

Given I go to “http://salesforce.com” on “Mozilla”

In the step we can use regular expression as follows: This regular expression means anything we can insert in that place.

@Given(“^I go to \”([^\”]*)\” on \”([^\”]*\”$”)


If we have to use multiple parameters in one test we use double quotes as below.

Given I go to "http://salesforce.com" on "Mozilla"
And I enter "username" as "ravurikumar01@gmail.com"
And I enter "password" as "Lodon23!"
And I click on "loginButton"
Then login should be "success"



Note: To update the Jar file version, update that in the pom.xml and type in command prompt go to the location and enter mvn eclipse:eclipse. Remember when we update project using this command feature files will move out of resources folder. We have to create the folder again.

Ensure src/main/java and src/main/resources have the same package name. 

Inside src/main/java folder step file resides and src/main/resources folder feature file resides. 

We have to create two more packages under src/main/java for util and config. Inside the config package we can create properties file for UAT, Prelive etc. to save the url’s password etc.

In environment property file we define the environments and uat property file we give uat specific urls, user names and passwords.

In production property file we define production environment urls and usernames and passwords.

For selenium page objects, we need to create a separate configuration file inside the src/main/java. Name it as OR.properties. To avoid hardcoding elements like css, xpath etc. we will use properties file OR.properties. So that we can access all the element objects from the property file.



 


We can give the parameters in feature file which are defined in prod_config and OR.properties. as follows.

  Scenario: Logging in salesforce
    Given I go to "loginURL" on "Mozilla"
    And I enter "loginusername" as "ravurikumar01@gmail.com"
    And I enter "loginpassword" as "Lodon23!"
    And I click on "loginButton"
    Then login should be "success"

How to initialise the property file?

In the salesforce.util package we need to create a class TestUtil class file. In the file create a method to initialise the property files.

Although this called TestUtil file, as per the industry standards we should name it as webconnector.

This WebConnector.java file is used for the below purposes.

To implement logging
To initialize properties file
This file will have selenium layer, we fire selenium commands using this file.

In a high level architecture all the feature files and property files will be calling to webconnector file.  The webconnector file will be storing the selenium code.

The WebConnector file will have generic methods as below and also have a constructor.
Public webconnector()
Public void openBrowser()
Public void navigate()
Public void click()
Public void type()
Public void select()
Public Boolean isElementpresent()

All these methods are used by step layer. In this whole framework there are 3 layers.

First Layer – Feature files -Number of feature files will be present
Second Layer – StepFiles- Number of step files will be present
Third Layer- WebConnector- Only one webconnector file will be present

Corresponding to feature and step definitions file there will be a webconnector file. All these file will call webconnector file to fire the commands.

To run this we need to create an object in logintest in step definition file. The object should be as follows.

WebConnector selenium = new WebConnector(); and import it. In the wbconnector file we have create constructor and put that in a try catch block. E.G.

We do not need a separate environment file, if we have same objects .i.e. elements in all the environments. So we can delete the environment file and copy the environment details in the OR .propertiesfile.

FileInput Stream class should be imported and initiate OR object and CONFIG object and give the location of the properties file.

Copy the location of the OR properties file and Config file and give the location as below. We should not hardcode the location (Refer to Module 7)

import java.io.FileInputStream;
import java.util.Properties;

public class WebConnector {

Properties OR = null;
Properties CONFIG =null;

 public WebConnector(){

if (OR==null){
//initialize OR
try{
OR = new Properties();
FileInputStream fs = new FileInputStream(System.getProperty("user.dir")+"\\src\\main\\java\\com\\qtpselenium\\app\\saleforce\\config\\OR.properties");
OR.load(fs);//This will load the OR Properties File

//initialize CONFIG to corresponding env
CONFIG = new Properties();
fs = new FileInputStream(System.getProperty("user.dir")+"\\src\\main\\java\\com\\qtpselenium\\app\\saleforce\\config\\"+OR.getProperty("testEnv")+"_config.properties");
CONFIG.load(fs);//This will load the CONFIG properties file
System.out.println(OR.getProperty("loginusername"));//This is to check OR file is initialised correctly
System.out.println(CONFIG.getProperty("loginURL"));//This is to check CONFIG file is initialised correctly			
}catch (Exception e){

System.out.println("Error on initializing properties files");
			}
Click on Runner.java and run as junit test to verify the file is initialised correctly.

In summary, we are telling WebConnector class to read the property file of test data (OR.Properties) and  the environment file (CONFIG. Properties). 

FileInputStream(System.getProperty("user.dir")+"\\src\\main\\java\\com\\qtpselenium\\app\\saleforce\\config\\"+OR.getProperty("testEnv")+"_config.properties");
CONFIG.load(fs);//This will load the CONFIG properties file

In the above path, if we want the property file to be read from test environment we can give “UAT_ Config.properties”. and If it is from production we can remove UAT and replace with “PROD_Config.properties” . In this way, we can dynamically change the environments.

As we are initializing web connector in Login test which is in step definitions. It will pick the test data and environment data from the properties file. The code will be written inside the WebConnector constructor as above. 

For all the layers to be joined together and run the feature using the data property files we have to create a Web connector class in UTIL package. In the webconnector file in the open browser method has to be created and copy the below code. If we want our selenium to be run on chrome browser we have to create a folder in project and create a new folder named as ‘Chrome’ and copy the chrome exe file. Similarly for IE.

	public void openBrowser(String browserType){
		if(browserType.equals("Mozilla")){
			driver = new FirefoxDriver();
		} else if (browserType.equals("Chrome")){
		System.setProperty("webdriver.chrome.driver",System.getProperty("user.dir")+"//chrome//chromedriver.exe");
driver = new ChromeDriver();
		}else if (browserType.equals("IE")){
			//set the IE server exe path and initialize
		    System.setProperty("Webdriver.ie.driver",System.getProperty("user.dir")+"//IE//IEDriverServer.exe");
			driver = new InternetExplorerDriver();
			}
		//maximize the browser
		
	driver.manage().window().maximize();
		//Global implicit wait
		driver.manage().timeouts().implicitlyWait(20, TimeUnit.SECONDS);
	}


public void navigate(String URL){
		driver.get(CONFIG.getProperty(URL));
		
		}

This is how we read data from the feature layer to the step layer and then go to the selenium layer. Data is actually coming from feature layer ultimately going to selenium layer (i.e. webconnector). But in between there will be a step files with runner class. These step files will help in generating 
html reports and implementing steps to the features etc.

Note:  Create separate packages to store properties files, step definition java files, webconnector java files. All these packages should come under src/main/java. But feature files should be stored in a separate package under src/main/resources.


Parallel Testing – GRID

If we have 3 tests test A,B,C and we can execute all the 3 tests through TestNG.xml by giving attribute parallel= tests in testing.xml. In this way all the 3 tests will be invoked by TestNG  parallelly.

When Do we use Grid?

Many people think that GRID runs the test cases parallelly, but it is not the GRID which runs the tests parallelly. For example:  if we want to run tests in five different machines then we use grid. If we want to run tests parallelly in a single machine we can use TestNg as well. 

In GRID, we have a centralised hub and we have nodes connected to that hub, Node means the machines. HUB is the centralised machine we keep the code in the centralised machine,(TestNg project). What testing project does is that when it runs it will run the tests parallelly. Hub will decide which machine the tests to run. We cannot choose which tests to run on which node. Hub dedicated the nodes to the test cases. It is very important to keep (driver.quit) command to close the browser in the end. If we do not use this command in the end every time to free up the node to run the next test, if this command is not used the nodes will not be freed up and the browser keeps running. 


How to integrate with Jenkins: If multiple members of the team works on the same code,  and do some changes in the java file and checks in the code to the server, it work well for the member 1 correctly. But if the member 2 checks in the code and run the build it may fail. This is due to other member 2 may not be aware of the changes made by member 1. To avoid this situation, we need a tool to inform the member of the team that something is wrong in the server with the code checked in. Jenkins is the tool that helps notifying the members of the team about the failures. Jenkins is used for continuous integration.

Continuous integration means multiple people deploying on the server and doing the development. 
Jenkins builds the system as soon as the deployment is complete. If the build fails, Jenkins sends immediate emails to the team members. There is no time lapse. Moreover using Jenkins, we can periodically (Schedule the project time) build the projects. 

Jenkins is deployed on a server, it will keep an eye on multiple people checking in and checking out the code. We can run ANT scripts, maven scripts etc.

To start Jenkins:

1.	Copy the war file path in cmd
2.	In CMD start entering the folder name as E.lG:   d:
3.	 E.g. D:\warfiles
4.	The command to start Jenkins in the cmd is :   java -jar jenkins.war
5.	In the command prompt wait for the following message to appear: info: Jenkins id fully up and running.
6.	In the browser enter localhost:8080


  
























OOPS CONCEPTS

Inheritance can be defined as the process where one class acquires the properties (methods and fields) of another. With the use of inheritance the information is made manageable in a hierarchical order.
The class which inherits the properties of other is known as subclass (derived class, child class) and the class whose properties are inherited is known as superclass (base class, parent class).
extends Keyword
extends is the keyword used to inherit the properties of a class. Following is the syntax of extends keyword.
Syntax
class Super {
   .....
   .....
}
class Sub extends Super {
   .....
   .....
}

Sample Code

Following is an example demonstrating Java inheritance. In this example, you can observe two classes namely Calculation and My_Calculation.
Using extends keyword, the My_Calculation inherits the methods addition() and Subtraction() of Calculation class.
Copy and paste the following program in a file with name My_Calculation.java
Example
class Calculation {
   int z;
	
   public void addition(int x, int y) {
      z = x + y;
      System.out.println("The sum of the given numbers:"+z);
   }
	
   public void Subtraction(int x, int y) {
      z = x - y;
      System.out.println("The difference between the given numbers:"+z);
   }
}

public class My_Calculation extends Calculation {
   public void multiplication(int x, int y) {
      z = x * y;
      System.out.println("The product of the given numbers:"+z);
   }
	
   public static void main(String args[]) {
      int a = 20, b = 10;
      My_Calculation demo = new My_Calculation();
      demo.addition(a, b);
      demo.Subtraction(a, b);
      demo.multiplication(a, b);
   }
}
Compile and execute the above code as shown below.
javac My_Calculation.java
java My_Calculation
After executing the program, it will produce the following result −
Output
The sum of the given numbers:30
The difference between the given numbers:10
The product of the given numbers:200
In the given program, when an object to My_Calculation class is created, a copy of the contents of the superclass is made within it. That is why, using the object of the subclass you can access the members of a superclass.
 
The Superclass reference variable can hold the subclass object, but using that variable you can access only the members of the superclass, so to access the members of both classes it is recommended to always create reference variable to the subclass.
If you consider the above program, you can instantiate the class as given below. But using the superclass reference variable ( cal in this case) you cannot call the method multiplication(), which belongs to the subclass My_Calculation.
Calculation cal = new My_Calculation();
demo.addition(a, b);
demo.Subtraction(a, b);
Note − A subclass inherits all the members (fields, methods, and nested classes) from its superclass. Constructors are not members, so they are not inherited by subclasses, but the constructor of the superclass can be invoked from the subclass.
The super keyword
The super keyword is similar to this keyword. Following are the scenarios where the super keyword is used.
•	It is used to differentiate the members of superclass from the members of subclass, if they have same names.
•	It is used to invoke the superclass constructor from subclass.
Differentiating the Members
If a class is inheriting the properties of another class. And if the members of the superclass have the names same as the sub class, to differentiate these variables we use super keyword as shown below.
super.variable
super.method();
Sample Code
This section provides you a program that demonstrates the usage of the super keyword.
In the given program, you have two classes namely Sub_class and Super_class, both have a method named display() with different implementations, and a variable named num with different values. We are invoking display() method of both classes and printing the value of the variable num of both classes. Here you can observe that we have used super keyword to differentiate the members of superclass from subclass.
Copy and paste the program in a file with name Sub_class.java.
Example
class Super_class {
   int num = 20;

   // display method of superclass
   public void display() {
      System.out.println("This is the display method of superclass");
   }
}

public class Sub_class extends Super_class {
   int num = 10;

   // display method of sub class
   public void display() {
      System.out.println("This is the display method of subclass");
   }

   public void my_method() {
      // Instantiating subclass
      Sub_class sub = new Sub_class();

      // Invoking the display() method of sub class
      sub.display();

      // Invoking the display() method of superclass
      super.display();

      // printing the value of variable num of subclass
      System.out.println("value of the variable named num in sub class:"+ sub.num);

      // printing the value of variable num of superclass
      System.out.println("value of the variable named num in super class:"+ super.num);
   }

   public static void main(String args[]) {
      Sub_class obj = new Sub_class();
      obj.my_method();
   }
}
Compile and execute the above code using the following syntax.
javac Super_Demo
java Super
On executing the program, you will get the following result −
Output
This is the display method of subclass
This is the display method of superclass
value of the variable named num in sub class:10
value of the variable named num in super class:20
Invoking Superclass Constructor
If a class is inheriting the properties of another class, the subclass automatically acquires the default constructor of the superclass. But if you want to call a parameterized constructor of the superclass, you need to use the super keyword as shown below.
super(values);
Sample Code
The program given in this section demonstrates how to use the super keyword to invoke the parametrized constructor of the superclass. This program contains a superclass and a subclass, where the superclass contains a parameterized constructor which accepts a string value, and we used the super keyword to invoke the parameterized constructor of the superclass.
Copy and paste the following program in a file with the name Subclass.java
Example
class Superclass {
   int age;

   Superclass(int age) {
      this.age = age; 		 
   }

   public void getAge() {
      System.out.println("The value of the variable named age in super class is: " +age);
   }
}

public class Subclass extends Superclass {
   Subclass(int age) {
      super(age);
   }

   public static void main(String argd[]) {
      Subclass s = new Subclass(24);
      s.getAge();
   }
}
Compile and execute the above code using the following syntax.
javac Subclass
java Subclass
On executing the program, you will get the following result −
Output
The value of the variable named age in super class is: 24
IS-A Relationship
IS-A is a way of saying: This object is a type of that object. Let us see how the extends keyword is used to achieve inheritance.
public class Animal {
}

public class Mammal extends Animal {
}

public class Reptile extends Animal {
}

public class Dog extends Mammal {
}
Now, based on the above example, in Object-Oriented terms, the following are true −
•	Animal is the superclass of Mammal class.
•	Animal is the superclass of Reptile class.
•	Mammal and Reptile are subclasses of Animal class.
•	Dog is the subclass of both Mammal and Animal classes.
Now, if we consider the IS-A relationship, we can say −
•	Mammal IS-A Animal
•	Reptile IS-A Animal
•	Dog IS-A Mammal
•	Hence: Dog IS-A Animal as well
With the use of the extends keyword, the subclasses will be able to inherit all the properties of the superclass except for the private properties of the superclass.
We can assure that Mammal is actually an Animal with the use of the instance operator.
Example
class Animal {
}

class Mammal extends Animal {
}

class Reptile extends Animal {
}

public class Dog extends Mammal {

   public static void main(String args[]) {
      Animal a = new Animal();
      Mammal m = new Mammal();
      Dog d = new Dog();

      System.out.println(m instanceof Animal);
      System.out.println(d instanceof Mammal);
      System.out.println(d instanceof Animal);
   }
}
This will produce the following result −
Output
true
true
true
Since we have a good understanding of the extends keyword, let us look into how the implements keyword is used to get the IS-A relationship.
Generally, the implements keyword is used with classes to inherit the properties of an interface. Interfaces can never be extended by a class.
Example
public interface Animal {
}

public class Mammal implements Animal {
}

public class Dog extends Mammal {
}
The instanceof Keyword
Let us use the instanceof operator to check determine whether Mammal is actually an Animal, and dog is actually an Animal.
Example
interface Animal{}
class Mammal implements Animal{}

public class Dog extends Mammal {

   public static void main(String args[]) {
      Mammal m = new Mammal();
      Dog d = new Dog();

      System.out.println(m instanceof Animal);
      System.out.println(d instanceof Mammal);
      System.out.println(d instanceof Animal);
   }
}
This will produce the following result −
Output
true
true
true
HAS-A relationship
These relationships are mainly based on the usage. This determines whether a certain class HAS-A certain thing. This relationship helps to reduce duplication of code as well as bugs.
Lets look into an example −
Example
public class Vehicle{}
public class Speed{}

public class Van extends Vehicle {
   private Speed sp;
} 
This shows that class Van HAS-A Speed. By having a separate class for Speed, we do not have to put the entire code that belongs to speed inside the Van class, which makes it possible to reuse the Speed class in multiple applications.
In Object-Oriented feature, the users do not need to bother about which object is doing the real work. To achieve this, the Van class hides the implementation details from the users of the Van class. So, basically what happens is the users would ask the Van class to do a certain action and the Van class will either do the work by itself or ask another class to perform the action.
Types of Inheritance
There are various types of inheritance as demonstrated below.
 
A very important fact to remember is that Java does not support multiple inheritance. This means that a class cannot extend more than one class. Therefore following is illegal −
Example
public class extends Animal, Mammal{} 
However, a class can implement one or more interfaces, which has helped Java get rid of the impossibility of multiple inheritance.






Java – Overriding

In the previous chapter, we talked about superclasses and subclasses. If a class inherits a method from its superclass, then there is a chance to override the method provided that it is not marked final.
The benefit of overriding is: ability to define a behavior that's specific to the subclass type, which means a subclass can implement a parent class method based on its requirement.
In object-oriented terms, overriding means to override the functionality of an existing method.
Example
Let us look at an example.
class Animal {
   public void move() {
      System.out.println("Animals can move");
   }
}

class Dog extends Animal {
   public void move() {
      System.out.println("Dogs can walk and run");
   }
}

public class TestDog {

   public static void main(String args[]) {
      Animal a = new Animal();   // Animal reference and object
      Animal b = new Dog();   // Animal reference but Dog object

      a.move();   // runs the method in Animal class
      b.move();   // runs the method in Dog class
   }
}
This will produce the following result −
Output
Animals can move
Dogs can walk and run
In the above example, you can see that even though b is a type of Animal it runs the move method in the Dog class. The reason for this is: In compile time, the check is made on the reference type. However, in the runtime, JVM figures out the object type and would run the method that belongs to that particular object.
Therefore, in the above example, the program will compile properly since Animal class has the method move. Then, at the runtime, it runs the method specific for that object.
Consider the following example −
Example
class Animal {
   public void move() {
      System.out.println("Animals can move");
   }
}

class Dog extends Animal {
   public void move() {
      System.out.println("Dogs can walk and run");
   }
   public void bark() {
      System.out.println("Dogs can bark");
   }
}

public class TestDog {

   public static void main(String args[]) {
      Animal a = new Animal();   // Animal reference and object
      Animal b = new Dog();   // Animal reference but Dog object

      a.move();   // runs the method in Animal class
      b.move();   // runs the method in Dog class
      b.bark();
   }
}
This will produce the following result −
Output
TestDog.java:26: error: cannot find symbol
      b.bark();
       ^
  symbol:   method bark()
  location: variable b of type Animal
1 error
This program will throw a compile time error since b's reference type Animal doesn't have a method by the name of bark.
Rules for Method Overriding
•	The argument list should be exactly the same as that of the overridden method.
•	The return type should be the same or a subtype of the return type declared in the original overridden method in the superclass.
•	The access level cannot be more restrictive than the overridden method's access level. For example: If the superclass method is declared public then the overridding method in the sub class cannot be either private or protected.
•	Instance methods can be overridden only if they are inherited by the subclass.
•	A method declared final cannot be overridden.
•	A method declared static cannot be overridden but can be re-declared.
•	If a method cannot be inherited, then it cannot be overridden.
•	A subclass within the same package as the instance's superclass can override any superclass method that is not declared private or final.
•	A subclass in a different package can only override the non-final methods declared public or protected.
•	An overriding method can throw any uncheck exceptions, regardless of whether the overridden method throws exceptions or not. However, the overriding method should not throw checked exceptions that are new or broader than the ones declared by the overridden method. The overriding method can throw narrower or fewer exceptions than the overridden method.
•	Constructors cannot be overridden.
Using the super Keyword
When invoking a superclass version of an overridden method the super keyword is used.
Example
class Animal {
   public void move() {
      System.out.println("Animals can move");
   }
}

class Dog extends Animal {
   public void move() {
      super.move();   // invokes the super class method
      System.out.println("Dogs can walk and run");
   }
}

public class TestDog {

   public static void main(String args[]) {
      Animal b = new Dog();   // Animal reference but Dog object
      b.move();   // runs the method in Dog class
   }
}
This will produce the following result −
Output
Animals can move
Dogs can walk and run





















Java – Polymorphism
Polymorphism is the ability of an object to take on many forms. The most common use of polymorphism in OOP occurs when a parent class reference is used to refer to a child class object.
Any Java object that can pass more than one IS-A test is considered to be polymorphic. In Java, all Java objects are polymorphic since any object will pass the IS-A test for their own type and for the class Object.
It is important to know that the only possible way to access an object is through a reference variable. A reference variable can be of only one type. Once declared, the type of a reference variable cannot be changed.
The reference variable can be reassigned to other objects provided that it is not declared final. The type of the reference variable would determine the methods that it can invoke on the object.
A reference variable can refer to any object of its declared type or any subtype of its declared type. A reference variable can be declared as a class or interface type.
Example
Let us look at an example.
public interface Vegetarian{}
public class Animal{}
public class Deer extends Animal implements Vegetarian{}
Now, the Deer class is considered to be polymorphic since this has multiple inheritance. Following are true for the above examples −
•	A Deer IS-A Animal
•	A Deer IS-A Vegetarian
•	A Deer IS-A Deer
•	A Deer IS-A Object
When we apply the reference variable facts to a Deer object reference, the following declarations are legal −
Example
Deer d = new Deer();
Animal a = d;
Vegetarian v = d;
Object o = d;
All the reference variables d, a, v, o refer to the same Deer object in the heap.
Virtual Methods
In this section, I will show you how the behavior of overridden methods in Java allows you to take advantage of polymorphism when designing your classes.
We already have discussed method overriding, where a child class can override a method in its parent. An overridden method is essentially hidden in the parent class, and is not invoked unless the child class uses the super keyword within the overriding method.
Example
/* File name : Employee.java */
public class Employee {
   private String name;
   private String address;
   private int number;

   public Employee(String name, String address, int number) {
      System.out.println("Constructing an Employee");
      this.name = name;
      this.address = address;
      this.number = number;
   }

   public void mailCheck() {
      System.out.println("Mailing a check to " + this.name + " " + this.address);
   }

   public String toString() {
      return name + " " + address + " " + number;
   }

   public String getName() {
      return name;
   }

   public String getAddress() {
      return address;
   }

   public void setAddress(String newAddress) {
      address = newAddress;
   }

   public int getNumber() {
      return number;
   }
}
Now suppose we extend Employee class as follows −
/* File name : Salary.java */
public class Salary extends Employee {
   private double salary; // Annual salary
   
   public Salary(String name, String address, int number, double salary) {
      super(name, address, number);
      setSalary(salary);
   }
   
   public void mailCheck() {
      System.out.println("Within mailCheck of Salary class ");
      System.out.println("Mailing check to " + getName()
      + " with salary " + salary);
   }
   
   public double getSalary() {
      return salary;
   }
   
   public void setSalary(double newSalary) {
      if(newSalary >= 0.0) {
         salary = newSalary;
      }
   }
   
   public double computePay() {
      System.out.println("Computing salary pay for " + getName());
      return salary/52;
   }
}
Now, you study the following program carefully and try to determine its output −
/* File name : VirtualDemo.java */
public class VirtualDemo {

   public static void main(String [] args) {
      Salary s = new Salary("Mohd Mohtashim", "Ambehta, UP", 3, 3600.00);
      Employee e = new Salary("John Adams", "Boston, MA", 2, 2400.00);
      System.out.println("Call mailCheck using Salary reference --");   
      s.mailCheck();
      System.out.println("\n Call mailCheck using Employee reference--");
      e.mailCheck();
   }
}
This will produce the following result −
Output
Constructing an Employee
Constructing an Employee

Call mailCheck using Salary reference --
Within mailCheck of Salary class
ailing check to Mohd Mohtashim with salary 3600.0

Call mailCheck using Employee reference--
Within mailCheck of Salary class
ailing check to John Adams with salary 2400.0
Here, we instantiate two Salary objects. One using a Salary reference s, and the other using an Employee reference e.
While invoking s.mailCheck(), the compiler sees mailCheck() in the Salary class at compile time, and the JVM invokes mailCheck() in the Salary class at run time.
mailCheck() on e is quite different because e is an Employee reference. When the compiler sees e.mailCheck(), the compiler sees the mailCheck() method in the Employee class.
Here, at compile time, the compiler used mailCheck() in Employee to validate this statement. At run time, however, the JVM invokes mailCheck() in the Salary class.
This behavior is referred to as virtual method invocation, and these methods are referred to as virtual methods. An overridden method is invoked at run time, no matter what data type the reference is that was used in the source code at compile time.




































Java – Abstraction


As per dictionary, abstraction is the quality of dealing with ideas rather than events. For example, when you consider the case of e-mail, complex details such as what happens as soon as you send an e-mail, the protocol your e-mail server uses are hidden from the user. Therefore, to send an e-mail you just need to type the content, mention the address of the receiver, and click send.
Likewise in Object-oriented programming, abstraction is a process of hiding the implementation details from the user, only the functionality will be provided to the user. In other words, the user will have the information on what the object does instead of how it does it.
In Java, abstraction is achieved using Abstract classes and interfaces.
Abstract Class 
A class which contains the abstract keyword in its declaration is known as abstract class.
•	Abstract classes may or may not contain abstract methods, i.e., methods without body ( public void get(); )
•	But, if a class has at least one abstract method, then the class must be declared abstract.
•	If a class is declared abstract, it cannot be instantiated.
•	To use an abstract class, you have to inherit it from another class, provide implementations to the abstract methods in it.
•	If you inherit an abstract class, you have to provide implementations to all the abstract methods in it.
Example
This section provides you an example of the abstract class. To create an abstract class, just use the abstract keyword before the class keyword, in the class declaration.
/* File name : Employee.java */
public abstract class Employee {
   private String name;
   private String address;
   private int number;

   public Employee(String name, String address, int number) {
      System.out.println("Constructing an Employee");
      this.name = name;
      this.address = address;
      this.number = number;
   }
   
   public double computePay() {
     System.out.println("Inside Employee computePay");
     return 0.0;
   }
   
   public void mailCheck() {
      System.out.println("Mailing a check to " + this.name + " " + this.address);
   }

   public String toString() {
      return name + " " + address + " " + number;
   }

   public String getName() {
      return name;
   }
 
   public String getAddress() {
      return address;
   }
   
   public void setAddress(String newAddress) {
      address = newAddress;
   }
 
   public int getNumber() {
      return number;
   }
}
You can observe that except abstract methods the Employee class is same as normal class in Java. The class is now abstract, but it still has three fields, seven methods, and one constructor.
Now you can try to instantiate the Employee class in the following way −
/* File name : AbstractDemo.java */
public class AbstractDemo {

   public static void main(String [] args) {
      /* Following is not allowed and would raise error */
      Employee e = new Employee("George W.", "Houston, TX", 43);
      System.out.println("\n Call mailCheck using Employee reference--");
      e.mailCheck();
   }
}
When you compile the above class, it gives you the following error −
Employee.java:46: Employee is abstract; cannot be instantiated
      Employee e = new Employee("George W.", "Houston, TX", 43);
                   ^
1 error
Inheriting the Abstract Class
We can inherit the properties of Employee class just like concrete class in the following way −
Example
/* File name: Salary.java */
public class Salary extends Employee {
   private double salary; // Annual salary
   
   public Salary(String name, String address, int number, double salary) {
      super(name, address, number);
      setSalary(salary);
   }
   
   public void mailCheck() {
      System.out.println("Within mailCheck of Salary class ");
      System.out.println("Mailing check to " + getName() + " with salary " + salary);
   }
 
   public double getSalary() {
      return salary;
   }
   
   public void setSalary(double newSalary) {
      if(newSalary >= 0.0) {
         salary = newSalary;
      }
   }
   
   public double computePay() {
      System.out.println("Computing salary pay for " + getName());
      return salary/52;
   }
}
Here, you cannot instantiate the Employee class, but you can instantiate the Salary Class, and using this instance you can access all the three fields and seven methods of Employee class as shown below.
/* File name : AbstractDemo.java */
public class AbstractDemo {

   public static void main(String [] args) {
      Salary s = new Salary("Mohd Mohtashim", "Ambehta, UP", 3, 3600.00);
      Employee e = new Salary("John Adams", "Boston, MA", 2, 2400.00);
      System.out.println("Call mailCheck using Salary reference --");
      s.mailCheck();
      System.out.println("\n Call mailCheck using Employee reference--");
      e.mailCheck();
   }
}
This produces the following result −
Output
Constructing an Employee
Constructing an Employee
Call mailCheck using Salary reference --
Within mailCheck of Salary class 
Mailing check to Mohd Mohtashim with salary 3600.0

 Call mailCheck using Employee reference--
Within mailCheck of Salary class 
Mailing check to John Adams with salary 2400.0
















Abstract Methods
If you want a class to contain a particular method but you want the actual implementation of that method to be determined by child classes, you can declare the method in the parent class as an abstract.
•	abstract keyword is used to declare the method as abstract.
•	You have to place the abstract keyword before the method name in the method declaration.
•	An abstract method contains a method signature, but no method body.
•	Instead of curly braces, an abstract method will have a semoi colon (;) at the end.
Following is an example of the abstract method.
Example
public abstract class Employee {
   private String name;
   private String address;
   private int number;
   
   public abstract double computePay();
   // Remainder of class definition
}
Declaring a method as abstract has two consequences −
•	The class containing it must be declared as abstract.
•	Any class inheriting the current class must either override the abstract method or declare itself as abstract.
Note − Eventually, a descendant class has to implement the abstract method; otherwise, you would have a hierarchy of abstract classes that cannot be instantiated.
Suppose Salary class inherits the Employee class, then it should implement the computePay() method as shown below −
/* File name : Salary.java */
public class Salary extends Employee {
   private double salary;   // Annual salary
  
   public double computePay() {
      System.out.println("Computing salary pay for " + getName());
      return salary/52;
   }
   // Remainder of class definition
}








































Encapsulation


Encapsulation is one of the four fundamental OOP concepts. The other three are inheritance, polymorphism, and abstraction.
Encapsulation in Java is a mechanism of wrapping the data (variables) and code acting on the data (methods) together as a single unit. In encapsulation, the variables of a class will be hidden from other classes, and can be accessed only through the methods of their current class. Therefore, it is also known as data hiding.
To achieve encapsulation in Java −
•	Declare the variables of a class as private.
•	Provide public setter and getter methods to modify and view the variables values.
Example
Following is an example that demonstrates how to achieve Encapsulation in Java −
/* File name : EncapTest.java */
public class EncapTest {
   private String name;
   private String idNum;
   private int age;

   public int getAge() {
      return age;
   }

   public String getName() {
      return name;
   }

   public String getIdNum() {
      return idNum;
   }

   public void setAge( int newAge) {
      age = newAge;
   }

   public void setName(String newName) {
      name = newName;
   }

   public void setIdNum( String newId) {
      idNum = newId;
   }
}
The public setXXX() and getXXX() methods are the access points of the instance variables of the EncapTest class. Normally, these methods are referred as getters and setters. Therefore, any class that wants to access the variables should access them through these getters and setters.
The variables of the EncapTest class can be accessed using the following program −
/* File name : RunEncap.java */
public class RunEncap {

   public static void main(String args[]) {
      EncapTest encap = new EncapTest();
      encap.setName("James");
      encap.setAge(20);
      encap.setIdNum("12343ms");

      System.out.print("Name : " + encap.getName() + " Age : " + encap.getAge());
   }
}
This will produce the following result −
Output
Name : James Age : 20

Benefits of Encapsulation
•	The fields of a class can be made read-only or write-only.
•	A class can have total control over what is stored in its fields.
•	The users of a class do not know how the class stores its data. A class can change the data type of a field and users of the class do not need to change any of their code.








































Java – Interfaces


An interface is a reference type in Java. It is similar to class. It is a collection of abstract methods. A class implements an interface, thereby inheriting the abstract methods of the interface.
Along with abstract methods, an interface may also contain constants, default methods, static methods, and nested types. Method bodies exist only for default methods and static methods.
Writing an interface is similar to writing a class. But a class describes the attributes and behaviors of an object. And an interface contains behaviors that a class implements.
Unless the class that implements the interface is abstract, all the methods of the interface need to be defined in the class.
An interface is similar to a class in the following ways −
•	An interface can contain any number of methods.
•	An interface is written in a file with a .java extension, with the name of the interface matching the name of the file.
•	The byte code of an interface appears in a .class file.
•	Interfaces appear in packages, and their corresponding bytecode file must be in a directory structure that matches the package name.
However, an interface is different from a class in several ways, including −
•	You cannot instantiate an interface.
•	An interface does not contain any constructors.
•	All of the methods in an interface are abstract.
•	An interface cannot contain instance fields. The only fields that can appear in an interface must be declared both static and final.
•	An interface is not extended by a class; it is implemented by a class.
•	An interface can extend multiple interfaces.
Declaring Interfaces
The interface keyword is used to declare an interface. Here is a simple example to declare an interface −
Example
Following is an example of an interface −
/* File name : NameOfInterface.java */
import java.lang.*;
// Any number of import statements

public interface NameOfInterface {
   // Any number of final, static fields
   // Any number of abstract method declarations\
}
Interfaces have the following properties −
•	An interface is implicitly abstract. You do not need to use the abstract keyword while declaring an interface.
•	Each method in an interface is also implicitly abstract, so the abstract keyword is not needed.
•	Methods in an interface are implicitly public.
Example
/* File name : Animal.java */
interface Animal {
   public void eat();
   public void travel();
}
Implementing Interfaces
When a class implements an interface, you can think of the class as signing a contract, agreeing to perform the specific behaviors of the interface. If a class does not perform all the behaviors of the interface, the class must declare itself as abstract.
A class uses the implements keyword to implement an interface. The implements keyword appears in the class declaration following the extends portion of the declaration.
Example
/* File name : MammalInt.java */
public class MammalInt implements Animal {

   public void eat() {
      System.out.println("Mammal eats");
   }

   public void travel() {
      System.out.println("Mammal travels");
   } 

   public int noOfLegs() {
      return 0;
   }

   public static void main(String args[]) {
      MammalInt m = new MammalInt();
      m.eat();
      m.travel();
   }
} 
This will produce the following result −
Output
Mammal eats
Mammal travels
When overriding methods defined in interfaces, there are several rules to be followed −
•	Checked exceptions should not be declared on implementation methods other than the ones declared by the interface method or subclasses of those declared by the interface method.
•	The signature of the interface method and the same return type or subtype should be maintained when overriding the methods.
•	An implementation class itself can be abstract and if so, interface methods need not be implemented.
When implementation interfaces, there are several rules −
•	A class can implement more than one interface at a time.
•	A class can extend only one class, but implement many interfaces.
•	An interface can extend another interface, in a similar way as a class can extend another class.
Extending Interfaces
An interface can extend another interface in the same way that a class can extend another class. The extends keyword is used to extend an interface, and the child interface inherits the methods of the parent interface.
The following Sports interface is extended by Hockey and Football interfaces.
Example
// Filename: Sports.java
public interface Sports {
   public void setHomeTeam(String name);
   public void setVisitingTeam(String name);
}

// Filename: Football.java
public interface Football extends Sports {
   public void homeTeamScored(int points);
   public void visitingTeamScored(int points);
   public void endOfQuarter(int quarter);
}

// Filename: Hockey.java
public interface Hockey extends Sports {
   public void homeGoalScored();
   public void visitingGoalScored();
   public void endOfPeriod(int period);
   public void overtimePeriod(int ot);
}
The Hockey interface has four methods, but it inherits two from Sports; thus, a class that implements Hockey needs to implement all six methods. Similarly, a class that implements Football needs to define the three methods from Football and the two methods from Sports.
Extending Multiple Interfaces
A Java class can only extend one parent class. Multiple inheritance is not allowed. Interfaces are not classes, however, and an interface can extend more than one parent interface.
The extends keyword is used once, and the parent interfaces are declared in a comma-separated list.
For example, if the Hockey interface extended both Sports and Event, it would be declared as −
Example
public interface Hockey extends Sports, Event
Tagging Interfaces
The most common use of extending interfaces occurs when the parent interface does not contain any methods. For example, the MouseListener interface in the java.awt.event package extended java.util.EventListener, which is defined as −
Example
package java.util;
public interface EventListener
{}
An interface with no methods in it is referred to as a tagging interface. There are two basic design purposes of tagging interfaces −
Creates a common parent − As with the EventListener interface, which is extended by dozens of other interfaces in the Java API, you can use a tagging interface to create a common parent among a group of interfaces. For example, when an interface extends EventListener, the JVM knows that this particular interface is going to be used in an event delegation scenario.
Adds a data type to a class − This situation is where the term, tagging comes from. A class that implements a tagging interface does not need to define any methods (since the interface does not have any), but the class becomes an interface type through polymorphism.











