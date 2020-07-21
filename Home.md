# SpecDrill Setup Guide 
# (v1.1.x - .NET Core 3.1 / .NET Standard 2.1)

Prerequisites:
- Visual Studio 2019 v16.6+ _(https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)_
- Chrome Browser  _(https://www.google.com/chrome/browser/desktop/index.html)_
- Install .NET Core 3.1+ SDK
- Create a new MsTest Test Project (.NET Core)
- Install latest SpecDrill nuget package from nuget.org
- Install latest SpecDrill.MsTest nuget package from nuget.org
- Install latest SpecDrill.SpecFlow nuget package from nuget.org (will use MsTest as test runner) [optional]

We will implement a small automation scenario:
 1. Go to google . com
 2. Search for "spec drill"
 3. Succeed if search results list contains a "Wikipedia" entry

To Be Continued...

# SpecDrill Setup Guide 
# (v1.0.x - .NET Framework version - **Legacy**)

Prerequisites:
- Visual Studio 2015+ _(https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)_
- Chrome browser _(https://www.google.com/chrome/browser/desktop/index.html)_

## Steps

1. Create a new Unit Test project in Visual Studio (MsTest)

2. Make sure your newly created project targets .Net Framework 4.6.1 
(setting is found in Project properties > Application > Target Framework)

3. Install SpecDrill NuGet Package from www.nuget.org official feed (search SpecDrill)

4. Run provided GoogleSearchTests.ShouldHaveResultsWhenSearchingGoogle() test case. 

5. Start writing your tests. 
(Have a look at PageObjects folder for Page Object / Control Object examples and 
at GoogleSearchTests.cs for a test example)

**Note:** SpecDrill NuGet package installs ChromeDriver NuGet package as a dependency.
As a consequence in **specDrillConfig.json** file, 
**webdriver.browserDriver** setting points to chrome and
**webdriver.browserDriversPath** setting points to installed ChromeDriver package location.


