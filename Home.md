var offerPanels = _driver.FindElements(By.ClassName("offerPanelDl"));
var firstPanel = offerPanels.First();

// Buscar el select cuyo id empieza por "financeMode"
var financeSelect = firstPanel.FindElement(By.CssSelector("select[id^='financeMode']"));

// Obtener el valor seleccionado
var selectElement = new SelectElement(financeSelect);
var selectedValue = selectElement.SelectedOption.Text;

// Assert
Assert.Equal("Lease", selectedValue);
