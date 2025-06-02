        [Fact]
        public void SendOrderResultsToBus_WithException_ShouldLogError()
        {
            // Arrange
            var service = CreateDefaultServices();

            _serviceBusMessageRepository.Setup(p => p.AddNewServiceBusMessageDataAsync(It.IsAny<ServiceBusMessageData>())).Throws(new Exception("New error"));

            // Act
            Action act = async () => await service.Object.SendOrderResultsToBus(It.IsAny<List<ProcessBusBase>>(), It.IsAny<string>(), It.IsAny<int>(), It.IsAny<int>());

            // Assert
            act.Should().Throw<Exception>();
            _plasmaLogger.Verify(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
        }


Me da este error:

Message: 
  System.InvalidOperationException : Cannot use action assertions on an async void method. Assign the async method to a variable of type Func<Task> instead of Action so that it can be awaited.
