# SpecDrill Setup Guide 
# (v1.1.x - .NET Core 3.1 / .NET Standard 2.1)

## Prerequisites:
- Visual Studio 2019 v16.6+ _(https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)_
- Chrome Browser  _(https://www.google.com/chrome/browser/desktop/index.html)_
- Install .NET Core 3.1+ SDK
- Create a new MsTest Test Project (.NET Core)
- Install latest SpecDrill.MsTest nuget package from nuget.org
- Install Selenium.WebDriver.ChromeDriver nuget package from nuget.org (the version of this package needs to be compatible with your chrome browser version, i assume first three segments should match, you will get an appropriate runtime error if browser version is not supported)
    o In my case at the time of writing: Chrome (83.0.4103.116) - Selenium.WebDriver.ChromeDriver (83.0.4103.3915)
- Install FluentAssertions nuget package from nuget.org


## We will implement a small automation scenario:
 1. Go to google . com
 2. Search for "spec drill"
 3. Succeed if search results list contains a "Wikipedia" entry

## Identifying our scenario's footprint
Now that we decided our test scenario, we need to identify our pages and the UI controls we will interact with.
For the aforementioned scenario, we are accessing 2 pages and we will define a web control for the repeated search result markup:
1. Google search page (WebPage)
     - search terms textbox
     - search button
2. Google search results (WebPage)
     - list of (Google search result (WebControl))

***

## Let's write some code. You noticed right, the code is in picture format and this is intentional since I want you to type it and get the real feel of using the framework!

1. First we will define the Google search page PageObject.
* Let's create the PageObject folder in our project so we have a place to add our PageObjects:

![PageObject folder will store your SpecDrill page objects](https://raw.githubusercontent.com/CosminSontu/SpecDrill/master/content/wiki/pageObject_folder.jpg)

Note: As you can see I created a MsTest Test project called SpecDrillTutorial.

2. Now that we have a place to store the page objects we will create the GoogleSearchPage page object. 
For this you will create a new class called GoogleSearchPage under your PageObject folder with following contents:

![GoogleSearchPage page object](https://raw.githubusercontent.com/CosminSontu/SpecDrill/master/content/wiki/pageObject_GoogleSearchPage.jpg)

**Note:** _What makes this class a SpecDrill page object is the fact that it derives from WebPage class._

_You can also see [Find] annotations which allow you to specify web elements selectors._

_The types used for declaring the elements you will interact with are important:_

_IElement denotes a regular web element_

_INavigationElement indicates that clicking this element you will navigate to a different page (GoogleSearchResultsPage)._

_Currently this page does not exist. Writing code this way is called "Programming by intention"._

**Tip:** You can create it by clicking the balloon that appears when hovering the squiggly section or when doing Ctrl + while your cursor is on the squiggly section and selecting **generate class in new file** option:

![use generate class in new file option](https://raw.githubusercontent.com/CosminSontu/SpecDrill/master/content/wiki/tips_generateClass.jpg)

3. Let's now define our GoogleSearchResultsPage page object (same procedure used for step 2).
GoogleSearchResultsPage.cs contents:

![GoogleSearchPage page object](https://raw.githubusercontent.com/CosminSontu/SpecDrill/master/content/wiki/pageObject_GoogleSearchPageResults.jpg)

4. Using same procedure let's add our missing SpecDrill web control and add the following content:

![GoogleSearchPage page object](https://raw.githubusercontent.com/CosminSontu/SpecDrill/master/content/wiki/webControl_GoogleSearchResultItemControl.jpg)

5. Now that we have our Page objects, the hard part is done. Let the fun begin by writing our automation code.

For this let's rename the default test class to something more meaningful like **ShouldFindWikipediaEntry** 

let's rename the default test method to **WhenSearchingForSpecDrill()**

After writing the automation code your class should look like this:


![GoogleSearchPage page object](https://raw.githubusercontent.com/CosminSontu/SpecDrill/master/content/wiki/test_codedScenario.jpg)

6. We are done writing code, but the test will fail for now since we need to perform one more step, and that is to configure the framework:
- specify our entry point, our starting page for our scenario by adding an entry to homepages section
- specify the browser driver path that we installed via Selenium.WebDriver.ChromeDriver NuGet package:

This is done by changing config as follows:

* Locate SpecDrill configuration file (specDrillConfig.json):

![GoogleSearchPage page object](https://raw.githubusercontent.com/CosminSontu/SpecDrill/master/content/wiki/config_locatingConfigFile.jpg)

* Specify the browser driver path so the framework can locate it.
     - If you don't know where it is, this is one way to get it: 
        ![GoogleSearchPage page object](https://raw.githubusercontent.com/CosminSontu/SpecDrill/master/content/wiki/config_gettingBrowserDriverPath.jpg)
     - Now you can set it:
        ![GoogleSearchPage page object](https://raw.githubusercontent.com/CosminSontu/SpecDrill/master/content/wiki/config_settingBrowserDriverPath.jpg)
* Specify the entry point for our test, the google search page, in homepages section of configuration file:

![GoogleSearchPage page object](https://raw.githubusercontent.com/CosminSontu/SpecDrill/master/content/wiki/config_addingGSPEntryPoint.jpg)



***

***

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



***
