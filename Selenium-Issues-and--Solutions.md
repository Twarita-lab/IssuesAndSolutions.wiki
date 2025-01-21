Welcome to the IssuesAndSolutions wiki! This page details all the Exceptions I got while working with Selenium Java.

1. org.openqa.selenium.NoSuchElementException
> If the locator is not correct and no / implicit / fluent wait was applied.

2. org.openqa.selenium.TimeoutException
> If the locator is not correct and explicit wait was applied.

3. org.openqa.selenium.ElementNotInteractableException
> Element might be covered with something, in this case close the other element 1st.
> Element might not be designed to receive click, in this case change the locator.

4. 