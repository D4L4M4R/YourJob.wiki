Ahora en mi test

[Fact]
public async Task Handle_WithCorrectData_ShouldReturnSuccess()
{
    // arrange
    var currentImages = GetImageModelModificationDTO(1, 0).Images;
    var campaignSQL = _fixture.Create<Domain.SimplyCampaignSQL>();
    var sut = InitSut();
    var command = new UpdateMarketplaceImagesCommand(It.IsAny<string>(), _campaignCosmos, campaignSQL, GetImageModelModificationDTO(1, 3), currentImages);

    sut.Setup(p => p.UpdateInCosmos(It.IsAny<UpdateMarketplaceImagesCommand>()));

    // act
    var result = await sut.Object.Handle(command);

    // assert
    sut.Verify(p => p.CheckEqual(command), Times.Once);
    _campaignRepository.Verify(p => p.AddEvolutionUpdateImagesGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);

    sut.Verify(p => p.ProcessImagesPhysically(It.IsAny<ImagesUpdateCommand>()), Times.Once);
    _campaignRepository.Verify(p => p.UpdateMarketplaceImages(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);

    sut.Verify(p => p.UpdateInCosmos(command), Times.Once);

    result.IsSuccessful.Should().BeTrue();
    result.Result.OperationIds.Should().BeEquivalentTo(operations);
    result.Errors.Should().HaveCount(0);
}

obtengo este error:

Message: 
  Moq.MockException : 
  Expected invocation on the mock should never have been performed, but was 1 times: p => p.AddEvolutionUpdateImagesGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>())
  
  Performed invocations:
  
     Mock<ICampaignRepository:1> (p):
  
        ICampaignRepository.AddEvolutionUpdateImagesGroups(1, "Update Marketplace image", "Image for the marketplace  are not being modified", null)
  

Stack Trace: 
  Mock.Verify(Mock mock, LambdaExpression expression, Times times, String failMessage) line 332
  Mock`1.Verify(Expression`1 expression, Times times) line 727
  Mock`1.Verify(Expression`1 expression, Func`1 times) line 741
  UpdateMarketplaceImagesCommandHandlerTest_L0.Handle_WithCorrectData_ShouldReturnSuccess() line 206
  --- End of stack trace from previous location ---