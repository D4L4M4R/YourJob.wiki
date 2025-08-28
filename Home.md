sut.Setup(x => x.CallAutoScoutToGetModels(It.IsAny<string>()))
       .ReturnsAsync(TestHelper.FillModels());

    sut.Setup(x => x.ModifyListing("ext1234")).ReturnsAsync(true);
