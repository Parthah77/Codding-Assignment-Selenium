# Codding-Assignment-Selenium
package introduction1;


	import org.openqa.selenium.*;
	import org.openqa.selenium.chrome.ChromeDriver;
	import org.openqa.selenium.support.ui.WebDriverWait;
	import org.openqa.selenium.support.ui.ExpectedConditions;
	import java.time.Duration;
	import java.util.List;

	public class WebTableTest {

	    public static void main(String[] args) {

	        WebDriver driver = new ChromeDriver();
	        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
	        driver.get("https://demoqa.com/webtables");
	        driver.manage().window().maximize();
	        // Counting the rows before adding
	        List<WebElement> rowsBefore = driver.findElements(By.className("rt-tr-group"));
	        int beforeCount = rowsBefore.size();
	        System.out.println("Rows before add: " + beforeCount);
	        // Clicking Add button
	        driver.findElement(By.id("addNewRecordButton")).click();
	        // Filling the form
	        driver.findElement(By.id("firstName")).sendKeys("Rahul");
	        driver.findElement(By.id("lastName")).sendKeys("Gumasthe");
	        driver.findElement(By.id("userEmail")).sendKeys("rahul@test.com");
	        driver.findElement(By.id("age")).sendKeys("23");
	        driver.findElement(By.id("salary")).sendKeys("23455");
	        driver.findElement(By.id("department")).sendKeys("QA");
	        driver.findElement(By.id("submit")).click();
	        //Verifing row count increased by 1
	        List<WebElement> rowsAfter = driver.findElements(By.className("rt-tr-group"));
	        int afterCount = rowsAfter.size();
	        System.out.println("Rows after add: " + afterCount);
	        if (afterCount == beforeCount + 1) {
	            System.out.println("Row count increased successfully");
	        }
	        //Finding row by email and clicking Edit
	        WebElement editButton = driver.findElement(
	                By.xpath("//div[text()='rahul@test.com']/parent::div//span[@title='Edit']")
	        );
	        editButton.click();
	        // Age Changing
	        WebElement ageField = driver.findElement(By.id("age"));
	        ageField.clear();
	        ageField.sendKeys("30");
	        driver.findElement(By.id("submit")).click();
	        // Updated age verify
	        WebElement updatedAge = driver.findElement(
	                By.xpath("//div[text()='rahul@test.com']/parent::div/div[3]")
	        );

	        if (updatedAge.getText().equals("30")) {
	            System.out.println("Age updated successfully");
	        }

	        driver.quit();
	    }
	}
