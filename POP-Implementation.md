This guide will walk you through setting up your project for cross-platform tests using the page object pattern. With minor edits you can also use this pattern for single platform tests.

1. Create a new test project or open up your existing one

1. Make sure the Xamarin.UITest NuGet package is fully up to date and the NUnit NuGet package is on version 2.6.4

1. Install the [Xamarin.UITest.POP NuGet package](https://www.nuget.org/packages/Xamarin.UITest.POP), which will add all the necessary files to your project

    Alternatively, you can manually add the following files to your project (making sure to change the namespaces to match your own):
    * [AppManager.cs](https://github.com/xamarin-automation-service/uitest-pop-example/blob/master/Xamarin.UITest.POPSample/AppManager.cs)
    * [BaseTestFixture.cs](https://github.com/xamarin-automation-service/uitest-pop-example/blob/master/Xamarin.UITest.POPSample/BaseTestFixture.cs)
    * [BasePage.cs](https://github.com/xamarin-automation-service/uitest-pop-example/blob/master/Xamarin.UITest.POPSample/BasePage.cs)
    * [PlatformQuery.cs](https://github.com/xamarin-automation-service/uitest-pop-example/blob/master/Xamarin.UITest.POPSample/PlatformQuery.cs)

1. Remove AppInitializer.cs (if it exists)

1. Edit `AppManager.StartApp` so that the calls to `ConfigureApp` point to the appropriate app binaries

    _If your test project is in the same solution as your application project(s), you can skip this step since the IDE will provide the binary location information to UITest directly_

    For Android:

    ```csharp
    app = ConfigureApp
        .Android
        .ApkFile("relative/path/to/binary.apk")
        .StartApp();
    ```

    For iOS simulators:

    ```csharp
    app = ConfigureApp
        .iOS
        .AppBundle("relative/path/to/binary.app")
        .StartApp();
    ```

    For iOS devices:

    ```csharp
    app = ConfigureApp
        .iOS
        .InstalledApp("com.company.bundleid")
        .StartApp();
    ```

1. Create a folder for your test classes and a folder for your page classes to help keep things organized

1. Create a page object classes that inherits from `BasePage` for each page in your app

1. Make sure that your test fixture classes inherit from `BaseTestFixture`. Your test fixtures should look like this:

    ```csharp
    public class Tests : BaseTestFixture
    {
        public Tests(Platform platform)
            : base(platform)
        {
        }

        [Test]
        public void AppLaunches()
        {
            app.Screenshot("First screen.");
        }
    }
    ```

1. Now, from your tests, call methods on the page objects to automate your app. For example:


    ```csharp
    [Test]
    public void LogInTest()
    {
        new LogInPage()
            .EnterCredentials("username", "password")
            .ConfirmLogIn();

        new HomePage();
    }
    ```