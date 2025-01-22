# Infosys_Technical_Round 1
1. Can you tell me what is the reason we shifted from Waterfall to Agile?
> I have observed I am very good in analyzing Requirements. In my experience, while we were in Waterfall if I found out some misunderstanding around the detail of what the customer wanted or got some suggestions, I had to schedule meeting or write mail to BA. If BA understood, he took it to client and it took a lot of time to ultimately get a clear answer and then separately BA had to take it with Development team.
     Then after shifting to Agile, we had grooming calls with PO, where whole team is present. There if any of us had any doubts we could directly ask the PO & all team comes to same page about the requirement.
     After that we all analyzed the stories individually and on the day of Sprint planning, client is also present. So, if we have some suggestions we can directly ask client and as whole team is there; before starting development itself the requirements are checked and confirmed.
     
> Similarly, during Sprint Review call after seeing the working functionality if client feels some changes are needed to make it better; they can give the story right away and we can start the development in next sprint only. In this fast changing world, it's very helpful from business perspective.

> Another thing is, with Waterfall testing comes at very end in a big bang approach, after everything is developed. So, fixing any issue is tough from budget perspective. I remember my first project. There a lots of bugs were coming in our pre-SIT.Actually we were hired to cope up with the issue fixes and regressions. Almost every other weekend we were called to do Regression. My seniors were tensed that the delivery is getting delayed and imagine how much extra client had to pay for all the weekends we worked.

>  From my personal opinion, I am very satisfied that we shifted to Agile. Specially if you are part of a SAFE Agile team, the whole business idea is way clear to everyone in the team. When I know the business, it's fun to work.

2. What is Interface?
> These are class with abstract methods for defining rules. The methods and variables must be public as Interface is meant to be implemented by other classes. The class can implement multiple Interfaces and add method bodies.
	100% abstraction is possible with Interface.
	
3. Can you give some example for Interface.
>  WebDriver is our most commonly used Interface in Selenium. 
ChromeDriver, ChromiumDriver, EdgeDriver, FirefoxDriver, InternetExplorerDriver, RemoteWebDriver, SafariDriver implements the WebDriver Interface and the commonly used Methods of WebDriver interface are get(), getCurrentUrl(), findEleemnet(), findElements(), close(), getPageSource(), getTitle(), getWindowHandle(), getWindowHandles(), manage(), navigate(), quit(), switchTo().

>  ITestListerner is an Interface of TestNG. The Listener class we create in our Framework implements the ITestListener interface and the abstract methods of ITestNGListener onTestStart(ITestResult result),  onTestFailure(ITestResult result), onTestSkipped(ITestResult result), onTestSuccess(ITestResult result), onTestFailedButWithinSuccessPercentage(ITestResult result), onTestFailedWithTimeout(ITestResult result), onStart(ITestContext context), onFinish(ITestContext context).

4. Write code for declaring driver object.
> System.setProperty(“webdriver.chrome.driver”, “path/to/chromedriver”); //was required till Selenium 3
 WebDriver driver = new ChromeDriver();
 
> The above is applicable for all other type of drivers, just change the Driver class name as per browser.
 
 5. WebDriver & ChromeDriver are class or Interface?
> WebDriver is an Interface; though ChromeDriver is a class.
 
6. Do you know Implicit and Explicit Wait? Tell me the difference. (repeated in Cognizant)
>  Yes.

>  Implicit wait is applied globally, while explicit wait is applied to specific elements or conditions

>  When implicit wait times out, it throws a "NoSuchElementException". When explicit wait times out, it throws a "TimeoutException".

>  Implicit wait syntax:
 		driver.manage().timeOuts().implicitlyWait(Duration.ofMillis(500));

>  Explicit wait syntax:
 		Wait<WebDriver> explicitWait = new WebDriverWait(driver, Duration.ofSeconds(2));
 		explicitWait.until(ExpectedConditions.visibilityOfElement(element)); //asked in Cognizant
 		explicitWait.until(ExpectedConditions.visibilityOfElementLocated(By locator)); //asked in Cognizant
 	
7. Do you know about Fluent Wait? 
 
> Yes. It's a type of Explicit wait only.
 
> With Fluent wait we need to create customized method for each type of conditions after declaring fluent wait object.
 
> If there are 2 massages coming one after another with same HTML properties & we need 2nd message; then Fluent wait can be used.
 Though, as of Selenium 4, if implicit wait and Explicit wait are used together; then the element will be searched until Explicit wait time with interval of Implicit wait time. So, same thing can be achieved.
 
> Wait<WebDriver> fluentWait = new FluentWait<WebDriver>(Driver).withTimeout(Duration.ofSeconds(2).pollingEvery(Duration.ofMillis(500).ignoring(NoSuchElementException.clss);
 
 		WebElement element = fluentWait.until(new Function<WebDriver, WebElement>() {
			public WebElement methodName(WebDriver driver) {
				return driver.findElement(By locator);
			}
		});

8. xpath with axes - Hotels xpath of MMT home ribbon, but start from div "chHeaderContainer" i.e. div of whole ribbon

> CSS: div.chHeaderContainer li:nth-child(2)

> XPath with axes: 	//div[@class='chHeaderContainer']//child::li[2] or
					//div[@class='chHeaderContainer']//descendant::li[2]
					
> Simple XPath: //div[@class='chHeaderContainer']//li[2]

> Reference: https://www.w3schools.com/xml/xpath_axes.asp

9. What is the latest Framework you have worked on?  //asked in Cognizant. Defining any

> TestNG framework with Cucumber wrapper

> Cucumber framework

10. Structure of Cucumber Framework. 
> 

11. What is Scenario and Scenario outline?  //asked in Cognizant
> Scenario is a single test, 

> Scenario outline is a template that allows you to run the same scenario multiple times with different data using "Examples" keyword.

12. Scroll through WebTable.
<div id="container" class="container">
<table class= "dataTable">
<tr>
 <th>First Name</th>
 <th>Last Name</th>
 <th>Age</th>
</tr>
<tr>
 <td>Jill</td>
 <td>Ann</td>
 <td>24</td>
</tr>
<tr>
 <td>Eve</td>
 <td>Anderson</td>
 <td>34</td>
</tr>
<tr>
 <td>James</td>
 <td>Levis</td>
 <td>28</td>
</tr>
 
</table>
</container>

> 		
		WebElement table = driver.findElement(By.cssSelector("table[role='table']"));
		List<WebElement> tableRows = table.findElements(By.cssSelector(" tr"));
		List<WebElement> tableHeaders = tableRows.get(0).findElements(By.cssSelector(" th"));

		int colNo = tableHeaders.size();
		ArrayList<String> columnHeader = new ArrayList<>();

		for (int i = 0; i < colNo; i++) {
			columnHeader.add(tableHeaders.get(i).getText());
		}

		for (int i = 1; i < tableRows.size(); i++) {
			List<WebElement> tableCol = tableRows.get(i).findElements(By.cssSelector(" td"));
			System.out.println("Data of row no " + i + " is - ");
			for (int j = 0; j < colNo; j++) {
				System.out.println("Value of " + columnHeader.get(j) + " is " + tableCol.get(j).getText());
			}

		}
		


13. Which Domains you have worked on?
> Airlines and Banking

 
# Infosys_TechnoManagerial_Round 2

1. Give a quick brief about yourself.

2. What is your years of experience?
> 8+ years

3. In that, how many years of experience you have in Automation?
> For Selenium + Java it's around 2 - 3 years and for TOSCA it's around a year. So, in total it's 3 - 4 years. 

4. What kind of Framework you have developed?
> Selenium with Cucumber.

5. In your Regression suite, typically how many test cases do you have? Thinking about the projects you have worked till now.
> The number of test cases in a regression suite can vary depending on the project, but it's common to have a few hundred or thousand test cases.
For Example in my current project it is around 1000 & there was small project / feature I worked on, that had around 30 case.

6. Typically in your production Release how many test cases do you execute as part of your Regression suite?
> So, if it's a planned release and we have time we will execute the full suite. But, if it's a hot fix we may execute a Smoke test only.
Also, during the release we perform sanity only.

7. So, the Automated Regression you are doing currently is it going to happen manually or there is a CICD pipeline?
> As of now, it'll be manual. Though, the ultimate vision is to integrate with CICD.

8. Have you done any execution or created any pipeline in CICD tool?
> Yes for my personal projects I have done, though I am yet to implement it in real time project.

9. If any failure happens or you need to see a log. How you do it in Jenkins? Any feature available?
>  When Jenkins is started from a command line with java -jar jenkins.war, the log file will be written to the JENKINS_HOME directory. If no value is assigned to the JENKINS_HOME environment variable, the log file will be written to the .jenkins/log directory.

> 

10. Do you know how to generate Automated report after execution of Jenkins?
> On a high level, 1st decide which type of report you want. Based on that install that plug-in inside Jenkins. Now in the Build section come to Post-build action, select to publish the desired kind of report. Fill all the necessary details and save. Next time when your job will run the desired report will be available.

11. So, TOSCA you are currently using for API testing right?
> Yes

12. What is the structure of the TOSCA framework?
> TOSCA is a module-based framework.

> 1st I have kept 1 Library folder with TOSCA x-scan module, 1 reference structure. Basically, anything that can be used across all projects.

> For us, we have 3 main Business towers – 
			So, for each Business Tower, I have created separate Component folders.

> Under each Component folder, 

> I again have separate Reusable Library that contains reusable Modules, Test Steps, Recovery scenarios etc specific for that Tower.

> Then for each project we have separate component folder. For each project.
a.	Requirements Section -> 
		i.	Requirement Folder for parent functionalities
				1.	Requirement Set for individual functionalities
						a.	Requirements for individual Features with Weightage
b.	Next for all technical information, we have 
		i.	Modules Section -> 
				1.	Module Folder for individual Features ->
						a.	Request with Attributes
						b.	Response with Attributes
c.	Next for adding business information, we have 
		i.	Test Case Section -> 
				1.	Approved, 
				2.	Ready for Approval, 
						a.	Tester A
						b.	Tester B
				3.	In_Work
						a.	Tester A
						b.	Tester B
								i.	Test Case-1 / Template
									1.	Request Test Step
									2.	Response Test Step
								ii.	TemplateInstance
									1.	All test cases 
d.	Test Sheet Section -> 
		i.	Test Sheet for individual Features ->
				1.	Instances as Test Cases & 
				2.	Attributes with separate values as instances
e.	Execution List ->
		i.	Smoke List with only positive case for each feature
		ii.	Regression List with all cases
		iii. Development List
				1.	Tester A
				2.	Tester B
f.	Reports – Can be customized. As of now we have not customized it.

Reusable Libraries will be used under Module or Test case as and when required.
Test Case connected with Modules, Test Sheet and Execution Section for completing the framework.
Template Instance connects with Requirements & Execution List connects with Requirement set to give overall health Analysis.

13. You have written you have used AWS. So, have you used any AWS services to store test data
> I have used AWS RDS for database testing, Cloudwatch for logs validation & SQS for checking lambda functionality. For storing anything, I haven't used AWS. Though Amazon Simple Storage Service (Amazon S3) is an AWS service that can be used to store test data. It's an object storage service that's designed to store and retrieve large amounts of data quickly and efficiently. 

14. You have 1 repo. Then let's say you have written 1 test script for a new user story. You will merger your code to master. What will be the process. Does everyone has access to master branch? // Similar asked in Cognizant
> 

15. Have you approved any merge request? Who was doing that earlier? // Similar asked in Cognizant
> 

16. As per your resume, you have "Collaborated closely with developers and product owners to understand requirements, identify test scenarios, and provide feedback on user stories resulting in a 10% cost reduction." How you achieved 10% cost reduction?
> 

17. In your resume you have written "Managed small teams by mentoring peers and encouraging open communications resulting in a 40% improvement in effective task closure timeline." How you have measured that 40%. Would you say if the work was taking 10 days earlier, now it's done within 6 days?

> 

18. Have you participated in defect triage meetings? What is your role there?

> Yes! So as of now, my role include scheduling the meeting and lead the discussion by going through all the defects highlighting how to reproduce them, what impact does it have, what might be the solution etc. Then send everyone MOM and follow with others about the resolutions.

19. Do you know what is the life cycle of a change request from tester's perspective? 

> Yes it's my favorite. It happened quite a few times that I have raised observation / clarification request / suggestion & that came back as CR. So, once I raise the ticket, the PO or BA takes it up with the client. If the client approves, it comes back as a new story. The developer add the change on top of last code. We test the main functionality and a Regression around that change also. Then it gets promoted to UAT or production.  

20. Do you know what is Extreme programming?

> Extreme Programming (XP) is an agile software development framework that aims to produce higher quality software and higher quality of life for the development team. XP is the most specific of the agile frameworks regarding appropriate engineering practices for software development.

> https://www.agilealliance.org/glossary/xp/#:~:text=Extreme%20Programming%20(XP)%20is%20an,engineering%20practices%20for%20software%20development.

21. Do you know the difference between MSA and SOW?

> MSA stands for Master Service Agreement, and SOW stands for Statement of Work. These are two common contracts used in business to establish the terms and conditions of a relationship between parties. 

> Master Service Agreement (MSA)
		A broad, overarching contract that sets the general terms and conditions for a business relationship 
		Covers multiple projects or transactions 
		Establishes conditions and terms that are common to all future hires and transactions 

> Statement of Work (SOW) 
		A detailed document that outlines the tasks, deliverables, and timelines for a specific project
		A legally binding document between a company and an external worker
		Helps keep everyone involved on the same page about project expectations
		
> MSAs and SOWs are often used in the tech sector. They can help streamline processes, reduce misunderstandings, and mitigate risks


22. What is Queue is Java?

> A queue is an object that represents a data structure designed to have the element inserted at the end of the queue, and the element removed from the beginning of the queue.

> It's part of Java Collections framework.

> Java.Util.Queue contains multiple elements before the process. The order of elements of the queue in Java is FIFO (first-in-first-out). It provides additional operations such as insertion, inspection, and deletion.

> Can be implemented with Java.util.LinkedList, Java.util.PriorityQueue

23. Logic for how to check if String 2 is available in String 1?

> Can be checked using contains() and indexOf().

> To check if String1 is present in String2 using contains(), String2.contains(String1);

> To check if String1 is present in String2 using indexOf(), String2.indexOf(String1). 
		If it returns "-1"; then String1 is not present in string2. 
		& if returns some other index, that's the starting position where String2 is present in String1.
		
24. Have you done mobile testing as well? Was it mainly Manual or any automation was involved?
> Yes I did android and iOs mobile app testing manually.

25. Method in Selenium to identify an object and select an option from a dropdown by using an index value.
> ObjectLocator.selectByIndex();

# Cognizant_Technical_Round 1
1. You were in Cognizant and again you are coming back? // Asked in Managerial Also
> Yes because I found out Cognizant's work culture matches more with my personal values. Also, I feel with the knowledge that I have gained in the last few years, I can contribute more to it's growth. & i am genuinely interested to be part of Cognizant's growth.

2. Tell me something about yourself that's not present in the Resume.
> I am learning RestAssured now & if I have given responsibility of certain task that I understand the important from business perspective, I will give my personal time also to accomplish that task. This is bad for my close people, but when I achieve that I find a great satisfaction. Then I give proper time to my family after office or take them on vacation, they start loving me again.

3. Tell me the structure of your framework. tell from src/test/java in that manner.
>

4. What is there in the Runner file?
> Runner file contains the Java test framework information JUnit or TestNG.
Feature & stepDefinition files location, Tags (if required), type of report as plugin.

5. Why you took Extent report? BDD has it's own report right?
> The report looks much cleaner with all the graphs and customizable details.

6. How you implemented Extent Report in Runner?
> 1st added cucumber-extentreport and extentreports as Dependencies. 
		Then created 1 extent-config.xml file for adding all customizable details like report theme, name etc.
		Next added reportConfigPath in configuration.propertied file.
		Then modified runner files as -
			
			@CucumberOptions( plugin = { "com.cucumber.listener.ExtentCucumberFormatter:target/cucumber-reports/report.html"})
			
			public class TestRunner {
					@AfterClass
						public static void writeExtentReport() {
								Reporter.loadXMLConfig(new File(FileReaderManager.getInstance().getConfigReader().getReportConfigPath()));
	}
}

7. Now in Hooks file there is Before and After methods as well?
> yes

8. Why you were taking screenshots for Failed cases only. Why not for Passed cases as well?
>  In software testing, the primary reason for taking screenshots only for failed test cases is that they provide the most valuable information for debugging and understanding the issue at hand; a screenshot of a successful test usually doesn't offer much insight into how the application is functioning correctly, while a screenshot of a failed test visually captures the unexpected state of the application, making it easier to identify the problem area. 

> Key points to consider:

> Efficiency:
		Capturing screenshots for every test case, regardless of the outcome, can generate a large volume of unnecessary images, cluttering the test report and making it harder to pinpoint the root cause of failures. 

> Focus on troubleshooting:
	When a test fails, the visual representation of the application state through a screenshot is crucial for developers to quickly understand what went wrong and how to fix it. 

> Reporting clarity:
	By only including screenshots for failed cases, the test report becomes more focused on areas needing attention, making it easier for stakeholders to interpret the results. 

> However, there might be situations where capturing screenshots for passed cases could be beneficial:

> Documenting edge cases:
	If a test case is particularly complex or covers a critical edge scenario, a screenshot of a successful run can serve as documentation for future reference.

> Visual validation:
	In cases where visual appearance is crucial (e.g., design testing), capturing screenshots for passed tests could be used to verify the layout and elements are as expected.
	
9. If you take screenshot for both pass and fail, how would you do that?
> Include the same takeScreenhsots() method in on onTestFinish() Listener for TestNG or @After hook for Cucumber.

10. How would you take information about the test?
> If using TestNG listener, we can take from ITestResult result.

11. How would you create Feature file?
>  Create file with .feature extension. 
		Then add Feature description with "Feature" tag.
		If some lines are expected to be repeated for all scenarios of the Feature, add that with "Background" keyword.
		Then Add "Scenario" and "Scenario Outline" for all the scenarios with proper "Given", "When", "Then" and "Examples". 
		
12. How do we provide difference data from feature file?
> Under "Examples:"  keyword with | (pipe) operators. 

> Scenario Outline:
	 When I login with username <usernameTestData> and password <passwordTestData>
   
   Examples:
   	| usernameTestData 	   | passwordTestData  |
   	| Testusername1		   |  testpwd1         |			
   	| Testusername2 	   |  testpwd2         |	
   	
> Then in the stepDefinition file,
		@Given("^I login with username (.+) and password (.+)$")
	public void i_login_with_username_and_password(String username, String password) {
						login(username, password);

	}

13. How you are declaring webElements in pageObject file?

> Mainly using pageFactory and FindBy
	@FindBy(locatorType = "<locator>") WebElement webElementName;
	
	In this way, the PageFactory.initElements(driver, this); inside constructor helps to get the driver information.
	
> Also, if some method needs By element only 
	By webElementByName = By.locatorType("<locator>");
	
14. Rate yourself in java on a scale of 1-10, 10 being the highest.
> I would go with 5 cause I can write small programs, understand given code, knows about collections framework etc; though for some complex scenarios need to check google.

15. Do you know about Collections framework?
>  Yes, The Collections Framework is a unified architecture (interface) for storing and manipulating groups of objects in Java.

> Majorly it's divided into 3 parts / interfaces - List, Set, Queue.

16. Where we use List and where we use Set in Selenium?
> List we use for findElements i.e., handling multiplewebElement with single locator.

> Set we use for windowHandles i.e., handling multiple windows or tabs of same driver.

17. WindowHandles and WindowHandle - what is the return type of these 2?

> WindowHandles return type is Set<String>

> WindowHandle return type is String

18. Write a code to switch to new window only if the next window is not the parent window.

> 
	String parentWindow = driver.getWindowHandle();
		
	Set<String> windows = driver.getWindowHandles();
	Iterator<String> it = windows.iterator();
		
		while(it.hasNext()) {
			String windowHandle = it.next();
			if(!windowHandle.equals(parentWindow)) {
				driver.switchTo().window(windowHandle);
			}
		}
		
19. What is the difference between GetWindowHandle and GetWindowHandles?

> the getWindowHandle() method returns the handle of the current window, 

> while getWindowHandles() returns the handles of all open windows.

20. Difference between HashMap and HashTable?

>  HashMap:
		Not synchronized by default, so it's not thread-safe. 
		This makes it faster and better for single-threaded or read-only scenarios.
		Allows one null key and multiple null values.
		Use when you need faster performance, have memory constraints, or don't require the keys to be stored in sorted order.

>  Hashtable
		Synchronized by default, so all its methods are thread-safe. 
		This makes it slower and less performant, especially in scenarios with high concurrent access.
		Does not allow keys or values to be set to null.		 
		Use when you need thread safety, like in multithreaded implementations. 

> ConcurrentHashMap: A good substitute for Hashtable when multithreading is required.

21. Except List, Set, Map what are there is Collections Framework?

>  Map doesn't come under Collections framework.

> Except List, Set, Queue also comes under Collections class.

22. Under List what are the other things?

> ArrayList, LinkedList and Vector

23. Write a code to reverse a String.

>  
	String str = "Abcdef";
		char[] strChar = str.toCharArray();
		String reveresed_str = "";
		
		for(int i=str.length(); i>0; i--) {
			reveresed_str=reveresed_str+strChar[i-1];
		}
		
		System.out.println("Reverse of "+str+ " is "+reveresed_str);
	}
	
24. Write a code to find Prime numbers from 1 to 100?

> 
	ArrayList<Integer> primeNumbers = new ArrayList<Integer>();

		for(int i=1; i<=100; i++) {
			int count=0;
			for(int j=1; j<i; j++) {
				if(i%j==0) count++;
			}
			
			if(count<2) primeNumbers.add(i);
		}
		
		System.out.println("list of prime number is "+primeNumbers);
	
25. From an Array with duplicates, write how many times each element is repeated. use Hashmap if possible.

> 
	

		int[] duplicatesArray = { 1, 3, 5, 2, 1, 5, 8, 2, 1, 4, 0, 2, 6, 8, 9, 0 };

		HashMap<Integer, Integer> countMap = new HashMap<Integer, Integer>();

		for (int i = 0; i < duplicatesArray.length; i++) {
			if (!countMap.containsKey(duplicatesArray[i])) {
				int count = 0;
				for (int j = i; j < duplicatesArray.length; j++) {
					if (duplicatesArray[i] == duplicatesArray[j])
						count++;
				}
				countMap.put(duplicatesArray[i], count);
			}

		}

		System.out.println(countMap);
	
26. How you were using Bitbucket? I mean how you were pushing code to bitbucket?
> 

27. Were not you using merge request or different branches? 
> 

28. Have you used Jenkins in real life projects ?
> No though I have done it for my personal projects.

29. How to set up a Job in Jenkins? 
> There are 3 main sections of Jenkins - "pre-requisite", "build" and "AfterTest". Neednto explain in this term properly.

30. How you are creating Framework in TOSCA? Where does Selenium comes here.
> Selenium projects can be moved to TOSCA for easier maintenance and speed up development. 

> For us, it's development from scratch. Check Infosys qa for ans.

31. How to handle Exceptions? Except try-catch and Throws what else?
>  If we are using TestNG, we can 
		> @Test(expectedExceptions = {exceptionclass.class, } or 
		> use softAssertion 
		> https://www.lambdatest.com/blog/exception-tests-in-testng/
> In Java, we can use throw statement or use if-else block also except try-catch or throws

32. Give some Examples of Java Exceptions?
> NullPointerException, ArrayIndexOutOfBoundsException, IllegalStateException, ArithmeticException, IllegalArgumentException, FileNotFoundException

33. Write xPath for selecting special fare radio button using typeOfPax text.
>
		String typeOfPaxForPromo = "Student";
		WebElement promoRadioBtn = driver.findElement
				(By.xpath("//div[text()='"+typeOfPaxForPromo+"']//ancestor::div[@class='fareCardItem ']//span[contains(@class,'Radio')]"));
		
34. Write xPath for selecting date from calendar based on integer date

> 
		String month="Jan";
		int date = 22;
		
		WebElement dateTobeSelected = driver.findElement
				(By.xpath("//div[contains(text(),'"+month+"')]/parent::div//following-sibling::div//p[text()='"+date+"']"));
		
35. What is Absolute and Relative xpath?
> Absolute xpath starts from the parent node and is written with "/" at the begining.

> Relative xpath starts from the anywhere and is written with "//" at the begining.

36. What is Method Overloading and what is method overriding?
> Method overloading is when multiple methods in a class have the same name but different parameters. 

> Method overriding is when a child class defines a method with the same name and parameters as a method in its parent class.

37. A child class defining a method with same name but different parameter - it's an example of method overloading or method overriding?

> it's an example of method overloading.

38. What will happen if a class is static?
> If a class is declared as "static," it means you cannot create instances of that class; 

> making there only one "instance" of the class accessible through the class name itself; 

> this is often used for utility classes containing helper functions that don't need specific object state.

39. What are the different Access modifiers and how they differ?

> private: Can be accessed within class only

> default i.e. nothing specified: Can be accessed anywhere in the package.

> Protected: Can be accessed anywhere in the package + Any child class outside of the package. 

> public: Can be accessed from anywhere

# Cognizant_TechoManagerial_Round 2

1. Let's say, you have a credit card application with different pages. Now you need to Automate it.
	The functionality is once you complete 1 page, then only you can move to other pages. Though the page headers are visible.
	There is another functionality, that only if you select the Resident check box, a drop down containing the States will be 	visible.
	1.1. you need to create the functionality from scratch. Help team to automate this. If you have any question you may ask.
	
	1.2. Can you use isEnabled() here for verifying if the other pages are inactive or not & if the dropdown is inactive or not ?
	

> 