There are several rules that we follow to make our version of the page object pattern consistent and useful. We've written many projects with this pattern and here is what has worked for us.

### 1. Each page in the app is a class in your test code

* If you navigate away from a page or if a modal view covers the page so that you can no longer interact with the page underneath, then it's a new page and you should define a new class in your test code.

* The page defines a "trait" that it passes to the `BasePage`'s constructor. The trait is some element unique to that page when fully loaded. The page will wait for the trait to appear before you can execute any other methods.

### 2. Page classes save queries for all the elements on the page as fields at the top of the file

* Don't define any queries inside methods. Define them all as fields at the top of the class and assign them in the constructor based on the platform:
	
	```csharp
	public class LogInPage : BasePage
	{
		readonly Func<AppQuery, AppQuery> EmailField;
		readonly Func<AppQuery, AppQuery> PasswordField;
		readonly Func<AppQuery, AppQuery> LogInButton;

		public LogInPage()
			: base(x => x.Id("log-in-image"), x => x.Id("sign-in-image"))
		{
			// The same for both platforms
			LogInButton = x => x.Id("log-in-button");

			if (OnAndroid)
			{
				EmailField = x => x.Id("android-email-field");
				PasswordField = x => x.Id("android-password-field");
			}

			if (OniOS)
			{
				EmailField = x=>x.Id("iOS-email-field");
				PasswordField = x => x.Id("iOS-password-field");
			}
		}
	}
	```
	
* This makes it easy to reuse and change the queries as needed.

### 3. Page classes define methods for all the actions that can be taken on that page
	
* The method's interaction with the page in the app should be obvious based on the name so that tests are easily readable.

* If the method navigates away from the page (e.g. taps a button that goes to another page in the app), the method should return `void` since you can no longer call more methods on that page.

* Methods that do not navigate away from the page should return their own type (using `return this;`) so that more methods can be called on the same object. This creates a fluent interface that is easy to work with.

	```csharp
	new LogInPage()
		.EnterCredentials("name", "password")
		.ConfirmLogIn();
	```

	The benefit of the fluent interface is that you don't need to save the page to a variable, the code thus becomes more concise.

### 4. Test methods consist only of calls to page methods

* Don't use `app.` in `[Test]` methods, that is the pages' job

* With few exceptions, tests should only instantiate new pages and make calls on those pages:

	```csharp
	[Test]
	public void LogInAndExploreTest()
	{
		new LogInPage()
			.EnterCredentials("name", "password")
			.ConfirmLogIn();

		new HomePage()
			.SelectFirstItem();

		// ...
	}
	```