Este test:

        [Fact]
        public async Task GetListingImages_ThrowsCommunicationException_OnInvalidJson()
        {
            // Arrange: 200 OK with JSON incompatible with AutoscoutListing
            var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
            handlerMock
                .Protected()
                .Setup<Task<HttpResponseMessage>>("SendAsync",
                    ItExpr.IsAny<HttpRequestMessage>(),
                    ItExpr.IsAny<CancellationToken>())
                .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
                {
                    Content = new StringContent("{\"images\":\"not-a-list\"}", Encoding.UTF8, "application/json")
                });

            var client = CreateHttpClient(handlerMock);

            // Act + Assert
            var ex = await Assert.ThrowsAsync<CommunicationException>(() =>
                _sut.GetListingImages(client, "https://api.example.com/listings", "abc", new AutoscoutListing { Hsn = "HSN-X" })
            );

            Assert.Equal(HttpStatusCode.OK, ex.HttpStatusCode);
        }


Me devuelve este error:

Message: 
Assert.Throws() Failure: No exception was thrown
Expected: typeof(PartnerCommunicator.Abstractions.Exceptions.CommunicationException)