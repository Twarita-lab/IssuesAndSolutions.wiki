# Infosys_Technical_Round 1
1. Can you tell me what is the reason we shifted from Waterfall to Agile?
> I have observed I am very good in analyzing Requirements. In my experience, while we were in Waterfall if I found out some misunderstanding around the detail of what the customer wanted or got some suggestions, I had to schedule meeting or write mail to BA. If BA understood, he took it to client and it took a lot of time to ultimately get a clear answer and then separately BA had to take it with Development team.
     Then after shifting to Agile, we had grooming calls with PO, where whole team is present. There if any of us had any doubts we could directly ask the PO & all team comes to same page about the requirement.
     After that we all analyzed the stories individually and on the day of Sprint planning, client is also present. So, if we have some suggestions we can directly ask client and as whole team is there; before starting development itself the requirements are checked and confirmed.
     
> Similarly, during Sprint Review call after seeing the working functionality if client feels some changes are needed to make it better; they can give the story right away and we can start the development in next sprint only. In this fast changing world, it's very helpful from business perspective.

> Another thing is, with Waterfall testing comes at very end in a big bang approach, after everything is developed. So, fixing any issue is tough from budget perspective. I remember my first project. There a lots of bugs were coming in our pre-SIT.Actually we were hired to cope up with the issue fixes and regressions. Almost every other weekend we were called to do Regression. My seniors were tensed that the delivery is getting delayed and imagine how much extra client had to pay for all the weekends we worked.

>  From my personal opinion, I am very satisfied that we shifter to Agile. Specially if you are part of a SAFE Agile team, the whole business idea is way clear to everyone in the team. When I know the business, it's fun to work.

2. What us Interface?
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
 		driver.manage().timeOuts().implicitlyWait(Duration.ofMillis(500)); //asked in Cognizant

>  Explicit wait syntax:
 		Wait<WebDriver> explicitWait = new WebDriverWait(driver, Duration.ofSeconds(2));
 		explicitWait.until(ExpectedConditions.visibilityOfElement(element)); //asked in Cognizant
 		explicitWait.until(ExpectedConditions.visibilityOfElementLocated(By element)); //asked in Cognizant
 	
7. Do you know about Fluent Wait? 
 
> Yes. It's a type of Explicit wait only.
 
> With Fluent wait we need to create customized method for each type of conditions after declaring fluent wait object.
 
> If there are 2 massages coming one after another with same HTML properties & we need 2nd message; then Fluent wait can be used.
 Though. if implicit wait and Explicit wait are used together; then the element will be searched until Explicit wait time with interval of Implicit wait time. So, same thing can be achieved.
 
> Wait<WebDriver> fluentWait = new FluentWait<WebDriver>(Driver).withTimeout(Duration.ofSeconda(2).pollingEvery(Duration.ofMillis(500).ignoring(NoSuchElementException.clss);
 
 		WebElement element = fluentWait.until(new Function<WebDriver, WebElement>() {
			public WebElement methodName(WebDriver driver) {
				return driver.findElement(By locator);
			}
		});

8. xpath with axes - Hotels xpath of MMT home ribbon, but start from div "chHeaderContainer" i.e. div of whole ribbon

> CSS: div.chHeaderContainer li:nth-child(2)

> XPath with axes: //div[@class='chHeaderContainer']//child::li[2] or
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

 