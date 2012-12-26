Library uses Selenium for interacting with web pages. So the you do not have to learn new syntax. All functionality is available through Compatibility Tester class. 

Create a new instance of the main class:

`1. CompatibilityTester compatibilityTester = new CompatibilityTester();`

Create a new instance of Selenium web browser (Any class, that extends WebDriver):

`2. FirefoxDriver driver = new FirefoxDriver();`

Open the required page:

`3. driver.get("http://www.vse.cz/");`

**Take a new screenshot and save to a local variable (value "home" is a unique indentifier of screenshot):**

**`4. Screenshot screenshot = compatibilityTester.takeScreenshot("home", driver);`**

Save variable screenshot into png file:

`5. compatibilityTester.saveScreenshotToFile(screenshot, "D:/temp/ssc");`

## Using Screenshot Repository
You can use The Screenshot Repository capability for automatic saving taked screenshots.
At first you need to set the path, where save new screenshots. It exist's two possible ways:

The first way:

`CompatibilityTester compatibilityTester = new CompatibilityTester("D:/temp/ssc");`

The second way:

`compatibilityTester.setScreenshotRepository(new ScreenshotFileRepository("D:/temp/ssc"));`

Now you can call simply method takeScreenshotAndSaveToRepo:

`compatibilityTester.takeScreenshotAndSaveToRepo("home", driver);`

***

After that, you may need to search in saved screenshots. The Screenshot Repository has capabilities for getting required screenshots. The searching is based on a Query By Example principle.

`ScreenshotRepository repository = compatibilityTester.getScreenshotRepository();`

`Screenshot queryScreenshot = new Screenshot();`

`queryScreenshot.setBrowserName("firefox");`

`queryScreenshot.setId("home");`

Getting the last screenshot, that corresponds with query object:

`Screenshot screenshot = repository.getLastScreenshotByExample(queryScreenshot);`

Getting the last two screnshots in timeline:

`List<Screenshot> lastTwoScreens = 
repository.getLastTwoScreenshotsByExample(queryScreenshot);`

Getting the all screenshots, that meet the request criteria:

List<Screenshot> listOfScreens = 
`repository.getScreenshotsByExample(queryScreenshot);`

## Using Screenshot Comparator
This functionality is  for graphical compating of two screenshots:

`driver.get("http://www.vse.cz/");`

`Screenshot homeScreenshot = compatibilityTester.takeScreenshot("home", driver);`

`driver.findElement(By.linkText("Profil školy")).click();`

`Screenshot profilScreenshot = compatibilityTester.takeScreenshot("profil", driver);`

`Screenshot compareResult = compatibilityTester.compare(homeScreenshot, profilScreenshot);`

And the result is:

![The Screenshot comparing](https://raw.github.com/pajikos/ssc/987f60219309a19a30972646d005181460eedd28/examples/same_browser.png)

You can use an other method composeDifference with the result:

![Difference (The same values are black)](https://raw.github.com/pajikos/ssc/987f60219309a19a30972646d005181460eedd28/examples/diffe.png)

## Using Screenshot Similarity
You can compute mathematical difference between two screenshots:

`float similarity = compatibilityTester.computeSimilarity(homeScreenshot, profilScreenshot);`
 
This method returns the value between 0 and 1 (0 means no compliance, 1 means that both images are the same).

