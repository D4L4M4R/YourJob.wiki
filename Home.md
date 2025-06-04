var error1 = new Mock<MarketplaceResultLine>();
error1.SetupGet(e => e.ErrorMessage).Returns("Error 1");

var error2 = new Mock<MarketplaceResultLine>();
error2.SetupGet(e => e.ErrorMessage).Returns("Error 2");

var errors = new List<MarketplaceResultLine> { error1.Object, error2.Object };
