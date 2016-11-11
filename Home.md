# SpecDrill Setup Guide

Prerequisites:
- Visual Studio 2015 _(https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)_

## Steps

1. Create a new Unit Test project in Visual Studio (MsTest)

2. Make sure your newly created project targets .Net Framework 4.6.1 
(setting is found in Project properties > Application > Target Framework)

3. Install SpecDrill NuGet Package from www.nuget.org official feed (search SpecDrill)

4. Start writing your tests. (Have a look 
[here](https://github.com/CosminSontu/SpecDrill/blob/master/SomeTests/PageObjects/Test002/GoogleSearchPage.cs) for a page object example and 
[here](https://github.com/CosminSontu/SpecDrill/blob/master/SomeTests/GoogleSearchTests.cs) for a test example)

**Note:** You have to modify your **specDrillConfig.json** file changing **webdriver.browserDriver** for choosing your target browser. Make sure you point the framework to the folder that contains the appropriate driver by setting its path in **webdriver.browserDriversPath** setting._

