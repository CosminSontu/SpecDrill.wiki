# SpecDrill Setup Guide

Prerequisites:
- Visual Studio 2015 _(https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)_
- Chrome browser _(https://www.google.com/chrome/browser/desktop/index.html)_

## Steps

1. Create a new Unit Test project in Visual Studio (MsTest)

2. Make sure your newly created project targets .Net Framework 4.6.1 
(setting is found in Project properties > Application > Target Framework)

3. Install SpecDrill NuGet Package from www.nuget.org official feed (search SpecDrill)

4. Start writing your tests. 
(Have a look at PageObjects folder for Page Object / Control Object examples and 
at GoogleSearchTests.cs for a test example)

**Note:** SpecDrill NuGet package also installs chrome driver NuGet package as a dependency, as a consequence **webdriver.browserDriver** setting in **specDrillConfig.json** points to chrome. Also the **webdriver.browserDriversPath** setting points to installed crhome driver package location.


