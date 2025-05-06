        [Fact]
        public void GetCloseOperationInfoList_WhenExceptionThrown_LogsAndThrows()
        {
            // Arrange
            var exception = new Exception("Something went wrong");

            mockRepo.Setup(r => r.GetOperationErrorListByStatus(false, 5, 2, out It.Ref<int>.IsAny))
                    .Throws(exception);

            var sut = new CloseOperationInfoService(mockLogger.Object, mockRepo.Object, mockOptions);

            // Act
            int totalCountOut;
            var act = () => sut.GetCloseOperationInfoList(false, 5, 2, out totalCountOut);

            // Assert
            act.Should().Throw<Exception>().WithMessage("Something went wrong");

            mockLogger.Verify(x => x.WriteLog(
                "ListCloseOperationInfo",
                LogCodes.Error,
                It.IsAny<string>(),
                It.Is<string>(msg => msg.Contains("Error Getting all the closing operation info in Cosmos")),
                It.Is<string>(msg => msg.Contains("Something went wrong"))
            ), Times.Once);
        }