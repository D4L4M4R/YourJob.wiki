Severity	Code	Description	Project	File	Line	Suppression State
Error (active)	CS1061	'AndWhichConstraint<ObjectAssertions, NoContentResult>' does not contain a definition for 'Or' and no accessible extension method 'Or' accepting a first argument of type 'AndWhichConstraint<ObjectAssertions, NoContentResult>' could be found (are you missing a using directive or an assembly reference?)	OmegaAdminAPI.Tests	C:\Projects\Omega-API\Plasma2API\XUnitTestOmegaAdminAPI\Controllers\CampaignsControllerTest_L0.cs	313	



[Theory]
[InlineData("InvalidStatus")]
[InlineData("SomethingElse")]
public async Task RetryOperations_WithInvalidCampaignStatus_ShouldThrowValidationException(string campaignStatus)
{
    // Act
    Func<Task> act = async () => await campaignsController.Object.RetryOperations("ES", campaignStatus, null, null);

    // Assert
    await act.Should().ThrowAsync<ValidationException>();
}
