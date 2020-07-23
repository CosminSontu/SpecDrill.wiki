# SpecDrill Setup Guide
(v1.0.x - .NET Framework version - Deprecated)
## Prerequisites:

* Visual Studio 2015+ (https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)
* Chrome browser (https://www.google.com/chrome/browser/desktop/index.html)
## Steps
* Create a new Unit Test project in Visual Studio (MsTest)

* Make sure your newly created project targets .Net Framework 4.6.1 (setting is found in Project properties > Application > Target Framework)

* Install SpecDrill NuGet Package from www.nuget.org official feed (search SpecDrill)

* Run provided GoogleSearchTests.ShouldHaveResultsWhenSearchingGoogle() test case.

* Start writing your tests. (Have a look at PageObjects folder for Page Object / Control Object examples and at GoogleSearchTests.cs for a test example)

**Note:** SpecDrill NuGet package installs ChromeDriver NuGet package as a dependency. As a consequence in specDrillConfig.json file, webdriver.browserDriver setting points to chrome and webdriver.browserDriversPath setting points to installed ChromeDriver package location.