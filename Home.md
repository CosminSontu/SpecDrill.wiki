# SpecDrill Setup Guide

Prerequisites:
- Visual Studio 2015 _(https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)_
- GitBash _(https://git-scm.com/downloads)_ **[OPTIONAL]**

## Steps

1. Create a new Unit Test project in Visual Studio (MsTest)

2. Install SpecDrill NuGet Package from www.nuget.org official feed

3. Start writing your tests. (Have a look [here](https://github.com/CosminSontu/SpecDrill/blob/master/SomeTests/GoogleSearchTests.cs) for an example)

**Note:** You have to modify your **specDrillConfig.json** file changing **webdriver.browserDriver** for choosing your target browser. Make sure you point the framework to the folder that contains the appropriate driver by setting its path in **webdriver.browserDriversPath** setting._

