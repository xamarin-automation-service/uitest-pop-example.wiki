* All the methods in UITest generally take in a query for the element to interact with. For example, `app.Tap(x => x.Id("log-in-button"))` uses the query `x => x.Id("log-in-button")` to define what to tap on. All queries are of type `Func<AppQuery, AppQuery>` and to define them you would need to write:

	```csharp
	Func<AppQuery, AppQuery> LogInButton;
	
	LogInButton = x => x.Id("log-in-button");
	```
	
	However, writing `Func<AppQuery, AppQuery>` for every query can get tiresome and isn't that descriptive. We can make defining queries easier by adding the following line with our using statements at the very top of the file:
	
	```csharp
	using Query = System.Func<Xamarin.UITest.Queries.AppQuery, Xamarin.UITest.Queries.AppQuery>;
	```
	
	This aliases `Func<AppQuery, AppQuery>` with `Query` so we can rewrite the first code like so:
	
	```csharp
	Query LogInButton;
	
	LogInButton = x => x.Id("log-in-button");
	```

* Remember to save queries for all the elements on the page as fields at the top of the file. But what if there are a lot of similar items on the page (e.g. list view items) and it doesn't make sense to define a new query for each one? You might want to pass a parameter into the query (e.g. the text or index of the item you are looking for) to make it easier.
	
	You can do this by defining a nested lambda expression that takes in the parameter that changes and _returns a query (lambda expression) based on that parameter_. This is how it would work:

	```csharp
	Func<string, Func<AppQuery, AppQuery>> ListItem;
	
	ListItem = itemName => x => x.Class("ListViewItem").Text(itemName);
	```
	
	Then to use it:
	
	```csharp
	app.Tap(ListItem("some item text"));
	```
	
	This is reusable and achieves our goal of keeping all query definitions at the top of our file, while still being functionally the same as writing:

	```csharp
	app.Tap(x => x.Class("ListViewItem").Text("some item text"));
	```