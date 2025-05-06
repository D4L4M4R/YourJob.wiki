        [Fact]
        public async Task ModifyBooking_WhenUpdateListReturnsError_ReturnsFalse()
        {
            // Arrange
            var booking = new OrderDocument { Id = "1" };

            mockOrdersCosmosRepository.Setup(r => r.UpdateList(It.IsAny<List<OrderDocument>>(), It.IsAny<StringBuilder>()))
                                      .Callback<List<OrderDocument>, StringBuilder>((_, sb) => sb.Append("error"))
                                      .Returns(Task.FromResult(new List<OrderDocument>().AsEnumerable()));

            var sut = GetSut();

            // Act
            var result = await sut.ModifyBooking(booking);

            // Assert
            result.Should().BeFalse();
        }

