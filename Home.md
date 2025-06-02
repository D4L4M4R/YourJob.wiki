Vale, paso de comprobar esa variable out. Ahora estoy intentando comprobar lo que devuelve la función CreateModifiedFields que tiene esta firma:

public List<string> CreateModifiedFields(string owner, out string textToLog, Dictionary<string, string> olderValues, string olderStatus, OrderReturnInfoSQL oldOrderReturnInfo, string insuranceReference, int? termInMonths, double? monthFee, string orderStatus, ReturnInfoOrderCountryPatch orderReturnInfo);

Dentro de la función:

        protected internal virtual List<string> HandleModifiedFields(string country, OrderPartnerPatchCommand orderSQL, bool partnerAction, string olderStatus, Dictionary<string, string> olderValues, OrderReturnInfoSQL oldOrderReturnInfo, out string textToLog)
        {
            textToLog = string.Empty;

            if (!partnerAction)
            {
                return new List<string>();
            }

            try
            {
                var marketplaceId = _orderRepository.GetOrderMarketplace(orderSQL.Id);
                if (marketplaceId == null)
                {
                    _plasmaLogger.WriteLog(((orderSQL?.Id) ?? 0).ToString(), LogCodes.Error, errorDescription: $"marketplace null for the order {orderSQL?.Id}");
                    throw new Exception($"marketplace null for the order {orderSQL?.Id}");
                }
                return _modifiedFieldsClient.GetFactory(marketplaceId).CreateModifiedFields(country, out textToLog, olderValues, olderStatus, oldOrderReturnInfo, orderSQL.InsuranceReference, orderSQL.TermInMonths, orderSQL.MonthFee, orderSQL.OrderStatus, orderSQL.ReturnInformation);
            }
            catch(Exception ex)
            {
                _plasmaLogger.WriteLog(((orderSQL?.Id)??0).ToString(), LogCodes.Error,errorDescription:$"Error getting the order marketplace for the order {orderSQL?.Id}",exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }


Mi test está así:

        [Fact]
        public void HandleModifiedFields_ShouldUpdateFields()
        {
            // Arrange
            var command = FillOrderPartner();
            var orderService = CreateDefaultServices(mockHandleModifiedFields: false);
            string textToLog;
            Mock<IAbstractFactoryModifiedFields> factoryModifiedFieldsClient =  new Mock<IAbstractFactoryModifiedFields>();

            _modifiedFieldsClient.Setup(x=> x.GetFactory(It.IsAny<string>())).Returns(factoryModifiedFieldsClient.Object);
            factoryModifiedFieldsClient.Setup(x => x.CreateModifiedFields(It.IsAny<string>(), out textToLog, It.IsAny<Dictionary<string, string>>(), It.IsAny<string>(), It.IsAny<OrderReturnInfoSQL>(), It.IsAny<string>(), It.IsAny<int>(), It.IsAny<double>(), It.IsAny<string>(), It.IsAny<ReturnInfoOrderCountryPatch>()))
                .Returns(new List<string> { "Var one", "Var two" });

            // Act
            var result = orderService.Object.HandleModifiedFields(It.IsAny<string>(), command, true, It.IsAny<string>(), It.IsAny<Dictionary<string, string>>(), It.IsAny<OrderReturnInfoSQL>(), out textToLog);

            // Assert
            result.Should().NotBeNull();
            result.Count.Should().Be(2);
        }

Pero obtengo este error:

Message: 
  Expected result not to be <null>.