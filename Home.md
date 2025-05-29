        [Fact]
        public async Task Handle_WithExceptionInRepository_ShouldThrow()
        {
            _campaignRepository.Setup(p => p.UpdateMarketplaceMetadata(It.IsAny<UpdateMetadataInfo>())).Throws(new InvalidOperationException("Repo error"));
            var sut = InitSut();
            var command = _fixture.Create<DeleteMarketplaceMetadataCommand>();

            Func<Task> action = async () => await sut.Object.Handle(command);

            await action.Should().ThrowAsync<InvalidOperationException>().WithMessage("Repo error");
        }