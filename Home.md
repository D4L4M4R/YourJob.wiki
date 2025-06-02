Me sigue diciendo:

Message: 
  Expected textToLog.Length to be greater than 0, but found 0.

Esto es lo que tengo:

        [Fact]
        public void HandleModifiedFields_ShouldUpdateFields()
        {
            // Arrange
            var command = FillOrderPartner();
            var orderService = CreateDefaultServices(mockHandleModifiedFields: false);
            string textToLog;
            Mock<IAbstractFactoryModifiedFields> factoryModifiedFieldsClient =  new Mock<IAbstractFactoryModifiedFields>();

            _modifiedFieldsClient.Setup(x=> x.GetFactory(It.IsAny<string>())).Returns(factoryModifiedFieldsClient.Object);
            factoryModifiedFieldsClient.Setup(x => x.CreateModifiedFields(It.IsAny<string>(), out It.Ref<string>.IsAny, It.IsAny<Dictionary<string, string>>(), It.IsAny<string>(), It.IsAny<OrderReturnInfoSQL>(), It.IsAny<string>(), It.IsAny<int>(), It.IsAny<double>(), It.IsAny<string>(), It.IsAny<ReturnInfoOrderCountryPatch>()))
                .Callback((string owner, 
                           out string textToLog, 
                           Dictionary<string, string> olderValues, 
                           string olderStatus, 
                           OrderReturnInfoSQL oldOrderReturnInfo, 
                           string insuranceReference, 
                           int ? termInMonths, 
                           double ? monthFee, 
                           string orderStatus, 
                           ReturnInfoOrderCountryPatch orderReturnInfo) =>
                {
                    textToLog = "Expected log";
                })
                .Returns(new List<string>());

            // Act
            orderService.Object.HandleModifiedFields(It.IsAny<string>(), command, true, It.IsAny<string>(), It.IsAny<Dictionary<string, string>>(), It.IsAny<OrderReturnInfoSQL>(), out textToLog);

            // Assert
            textToLog.Length.Should().BeGreaterThan(0);
        }

Qué me falta o qué tengo mal?