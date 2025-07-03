Tengo esto en un proyecto de selenium:

using OpenQA.Selenium;

namespace Omega_Console_Selenium.Pages
{
    public class AdvantageCodesManagementPage : BasePage
    {
        public AdvantageCodesManagementPage(IWebDriver driver) : base(driver)
        {            
        }

        public IWebElement CodeInput => _driver.FindElement(By.XPath("//input[@name='code']"));
        public IWebElement ExternalIdInput => _driver.FindElement(By.XPath("//input[@name='externalId']"));
    }
}


using OpenQA.Selenium;
using OpenQA.Selenium.Support.UI;

namespace Omega_Console_Selenium.Pages
{
	public abstract class BasePage
	{
		protected IWebDriver _driver;

		protected BasePage(IWebDriver driver)
		{
			_driver = driver;
		}

		public void WaitForElementToBecomeVisible(Func<IWebElement> element, TimeSpan ts)
		{
			var wait = new WebDriverWait(_driver, ts);
			wait.Until(_ => element.Invoke().Displayed);
		}		
	}
}


using OpenQA.Selenium;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Omega_Console_Selenium.Pages
{
    public class MenuPage : BasePage
	{
		public MenuPage(IWebDriver driver):base(driver)
		{
		}

		//public IWebElement Campaigns => _driver.FindElement(By.CssSelector("#Campaigns"));
		public IWebElement Campaigns => FindOptionMenuByContainsText("Campaigns");
		public IWebElement CampaignsSearcher => FindOptionMenuByTextSimple("Campaigns Searcher");
        //public IWebElement CampaignsSearcher => _driver.FindElement(By.CssSelector("#CampaignsSearcher"));
        public IWebElement AdvantageCodesManagement => FindOptionMenuByTextSimple("Advantage Codes Management");

        public void ClickOnCampaignsMenu()
		{
			WaitForElementToBecomeVisible(() => Campaigns, TimeSpan.FromSeconds(15));
			Campaigns.Click();
		}

		public void ClickOnCampaignsSearcherMenu()
		{
			WaitForElementToBecomeVisible(() => Campaigns, TimeSpan.FromSeconds(15));
			Campaigns.Click();
			WaitForElementToBecomeVisible(() => CampaignsSearcher, TimeSpan.FromSeconds(15));
			CampaignsSearcher.Click();
		}

		public void ClickOnAdvantageCodesManagementMenu()
		{
            WaitForElementToBecomeVisible(() => Campaigns, TimeSpan.FromSeconds(15));
            Campaigns.Click();

            WaitForElementToBecomeVisible(() => AdvantageCodesManagement, TimeSpan.FromSeconds(15));
            AdvantageCodesManagement.Click();
        }


        private IWebElement FindOptionMenuByText(string text)
		{
			var path = $"//ul//li[.//a[text()='{text}']]";
			return _driver.FindElement(By.XPath(path));
		}

		private IWebElement FindOptionMenuByContainsText(string text)
		{
			var path = $"//ul//li[.//a[contains(text(),'{text}')]]";
			return _driver.FindElement(By.XPath(path));
		}

		private IWebElement FindOptionMenuByTextSimple(string text)
		{
			var path = $"//a[contains(text(),'{text}')]";
			return _driver.FindElement(By.XPath(path));
		}

	}
}


using OpenQA.Selenium;
using OpenQA.Selenium.Edge;
using OpenQA.Selenium.Support.UI;

namespace Omega_Console_Selenium.Bases
{
    public abstract class BaseTest : IDisposable
    {
        protected IWebDriver Driver { get; private set; }

        public BaseTest(bool withBrowser=true)
        {
            var options = new EdgeOptions();
            options.AddArgument("start-maximized");
			if(!withBrowser)
                options.AddArgument("headless");
			Driver = new EdgeDriver(options);
        }
        public void WaitForElementToBecomeVisible(Func<IWebElement> element, TimeSpan ts)
        {
            var wait = new WebDriverWait(Driver, ts);
            wait.Until(_ => element.Invoke().Displayed);
        }
		public void WaitForElementToBecomeVisible(Func<IWebElement> element)
		{
			this.WaitForElementToBecomeVisible(element, TimeSpan.FromSeconds(15));
		}
		public void WaitUntilPageLoaded(string url, TimeSpan ts)
		{
			var wait = new WebDriverWait(Driver, ts);
			wait.Until(d => d.Url.Contains(url));
		}
		public void WaitUntilPageLoaded(string url)
		{
			this.WaitUntilPageLoaded(url, TimeSpan.FromSeconds(10));
		}
		protected WebDriverWait GiveMeWaiter(int seconds = 15)
		{
			return new WebDriverWait(Driver, TimeSpan.FromSeconds(seconds));
		}
		protected void GoHome()
		{
			Driver.Navigate().GoToUrl(ConfigurationProvider.Configuration["appUri"]!);
			//Wait page to load (after login)
			var wait = GiveMeWaiter(25);
			try
			{
				wait.Until(d => !d.Url.Contains("https://login.microsoftonline.com/"));
			}
			catch (WebDriverTimeoutException)
			{
				Assert.Fail("No login page passed");
				return;
			}
		}
		public void Dispose()
        {
            Driver.Quit();
            Driver.Dispose();
        }
    }
}


Y estoy haciendo este test:

using Omega_Console_Selenium.Bases;
using Omega_Console_Selenium.Pages;

namespace Omega_Console_Selenium.Tests
{
    public class AdvantageCodesManagementTest : BaseTest
    {
        private readonly MenuPage menuPage;
        private readonly AdvantageCodesManagementPage advantageCodesManagementPage;

        public AdvantageCodesManagementTest()
        {
            menuPage = new MenuPage(Driver);
            advantageCodesManagementPage = new AdvantageCodesManagementPage(Driver);
        }

        [Fact]
        public void ShouldNavigateToAdvantageCodesManagementAndFill_CodeAndExternalIdInputs()
        {
            //Arrange
            GoHome();

            menuPage.ClickOnAdvantageCodesManagementMenu();

            //Arrange until page loads
            WaitForElementToBecomeVisible(() => advantageCodesManagementPage.CodeInput);

            advantageCodesManagementPage.CodeInput.Clear();
        }
    }
}

cómo puedo escribir un valor en el campo advantageCodesManagementPage.CodeInput?