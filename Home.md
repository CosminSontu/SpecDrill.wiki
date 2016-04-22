# SpecDrill Setup Guide

Prerequisites:
- Visual Studio 2015 _(https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)_
- GitBash _(https://git-scm.com/downloads)_ **[OPTIONAL]**

## Steps

1. Download SpecDrill sources
- if GitBash is installed, navigate to a chosen local folder and get sources by running following command:
    _ git clone https://github.com/CosminSontu/SpecDrill_

- if GitBash is not installed, click on **"Download Zip"** button of this repository and unzip it in a chosen local folder.

2. Navigate to SpecDrill folder from your chosen location and open SpecDrill.sln with Visual Studio 2015

3. Right click on your root solution node and click **"Restore NuGet Packages"**.

4. Build your solution. _(Ctrl+Shift+B)_

5. Run Tests : Navigate in VS 2015 menu: Test > Run > All Tests _(Ctrl + R, A)
   See test results in Test Explorer.

**Note:** _by default, the framework runs with Mozilla driver which does not require an external driver executable. If you modify your **specDrillConfig.json** file changing **webdriver.browserDriver** setting to a different value, make sure you point the framework to the folder that contains the appropriate driver by setting its path in **webdriver.browserDriversPath** setting._

