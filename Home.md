var sliderHandle = _driver.FindElement(By.CssSelector("#slider-range-lease .ui-slider-handle"));

var actions = new Actions(_driver);
actions.DragAndDropToOffset(sliderHandle, 100, 0).Perform(); // mueve 100 píxeles a la derecha
