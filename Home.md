# SpecDrill Setup Guide 
# (v1.1.x - .NET Core 3.1 / .NET Standard 2.1)

Prerequisites:
- Visual Studio 2019 v16.6+ _(https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)_
- Chrome Browser  _(https://www.google.com/chrome/browser/desktop/index.html)_
- Install .NET Core 3.1+ SDK
- Create a new MsTest Test Project (.NET Core)
- Install latest SpecDrill.MsTest nuget package from nuget.org

We will implement a small automation scenario:
 1. Go to google . com
 2. Search for "spec drill"
 3. Succeed if search results list contains a "Wikipedia" entry

Now that we decided our test scenario, we need to identify our pages and the UI controls we will interact with.
For the aforementioned scenario, we are accessing 2 pages and we will define a web control for the repeated search result markup:
1. Google search page <<Page>>
     - search terms textbox
     - search button
2. Google search results <<Page>>
     - list of (Google search result <<Control>>)

***

Let's write some code!
1. First we will define the Google search page PageObject.
* Let's create the PageObject folder in our project to store our PageObjects:

![PageObject folder will store your SpecDrill page objects](https://raw.githubusercontent.com/CosminSontu/SpecDrill/master/content/wiki/pageObject_folder.jpg)

Note: As you can see I created a MsTest Test project called SpecDrillTutorial.

2. Now that we have a place to store the page objects we will create the GoogleSearchPage page object. 
For this you will create a new class called GoogleSearchPage under your PageObject folder with following contents:

[https://github.com/CosminSontu/SpecDrill/blob/b7b74f4b26894fd6176d85fbdd3d83ecd7fb03d8/SpecDrill.Samples.MsTest/PageObjects/GoogleSearchPage.cs#L1-L13](snip)

<script src="https://gist.github.com/CosminSontu/c9c010eaf279130fa784dcfc624df361.js"></script>

Note: What makes this class a SpecDrill page object is the fact that it derives from WebPage class.
You can also see [Find] annotations which allow you to specify web elements selectors.
The types used for declaring the elements you will interact with are important:
IElement denotes a regular web element
INavigationElement indicates that clicking this element you will navigate to a different page (GoogleSearchResultsPage).
Currently this page does not exist. Writing code this way is called "Programming by intention".
3. Let's now define our GoogleSearchResultsPage page object (same procedure used for step 2).
GoogleSearchResultsPage.cs contents:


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
