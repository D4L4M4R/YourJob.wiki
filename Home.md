En este método:

        [Fact]
        public void GetPartnerByCode_WhenInCache_ReturnsCachedValue()
        {
            // Arrange
            var partner = new PartnerDocument { Code = "P001" };
            var cacheKey = "_PartnerByCodeCache_P001";
            mockCache.Object.Set(cacheKey, partner);

            var sut = new PartnerService(partnerCosmosRepository.Object, mockSettings, mockLogger.Object, mockCache.Object);

            // Act
            var result = sut.GetPartnerByCode("P001");

            // Assert
            result.Should().Be(partner);
        }

En la línea 

mockCache.Object.Set(cacheKey, partner);

me da esta excepción:

System.NullReferenceException : Object reference not set to an instance of an object.