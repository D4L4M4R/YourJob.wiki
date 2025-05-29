En el test:

        [Fact]
        public async Task SetAllImages_WithUpdateUrlFalse_ShouldCallUpdateMethods()
        {
            // Arrange
            var campaign = CampaignImagesFactory.GetCampaignImageList();
            var images = CampaignImagesFactory.GetValidImageCommandList();

            _campaignImagesService.Setup(s => s.UpdateMainImage(It.IsAny<ImageCommand>(), It.IsAny<SimplyCosmosCampaign>())).Returns(true);
            _campaignImagesService.Setup(s => s.UpdateOtherImages(It.IsAny<SimplyCosmosCampaign>(), It.IsAny<List<ImageCommand>>())).Returns(true);

            // Act
            var result = await _campaignImagesService.Object.SetAllImages(campaign, images, updateUrl: false);

            // Assert
            result.Should().BeEmpty();
        }

Me da este error:

  Message: 
    System.NotSupportedException : Unsupported expression: s => s.UpdateMainImage(It.IsAny<ImageCommand>(), It.IsAny<SimplyCosmosCampaign>())
    Non-overridable members (here: CampaignImagesService.UpdateMainImage) may not be used in setup / verification expressions.

  Stack Trace: 
    Guard.IsOverridable(MethodInfo method, Expression expression) line 99
    MethodExpectation.ctor(LambdaExpression expression, MethodInfo method, IReadOnlyList`1 arguments, Boolean exactGenericTypeArguments, Boolean skipMatcherInitialization, Boolean allowNonOverridable) line 87
    ExpressionExtensions.<Split>g__Split|5_0(Expression e, Expression& r, MethodExpectation& p, Boolean assignment, Boolean allowNonOverridableLastProperty) line 219
    ExpressionExtensions.Split(LambdaExpression expression, Boolean allowNonOverridableLastProperty) line 149
    Mock.SetupRecursive[TSetup](Mock mock, LambdaExpression expression, Func`4 setupLast, Boolean allowNonOverridableLastProperty) line 645
    Mock.Setup(Mock mock, LambdaExpression expression, Condition condition) line 500
    Mock`1.Setup[TResult](Expression`1 expression) line 452
    CampaignImagesServiceTest_L0.SetAllImages_WithUpdateUrlFalse_ShouldCallUpdateMethods() line 982
    --- End of stack trace from previous location ---