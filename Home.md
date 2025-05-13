using AutoFixture;
using FluentAssertions;
using OmegaPartnerAPI.Automapper;
using OmegaPartnerAPI.Models;
using Xunit;
using System.Collections.Generic;

public class OrderMapperTests
{
    private readonly Fixture _fixture;
    private readonly OrderMapper _mapper;

    public OrderMapperTests()
    {
        _fixture = new Fixture();
        _mapper = new OrderMapper();
    }

    [Fact]
    public void MapOrderModelToCommand_WithNullModel_ReturnsNull()
    {
        var result = _mapper.MapOrderModelToCommand(null);
        result.Should().BeNull();
    }

    [Fact]
    public void MapOrderModelToCommand_WithValidModel_MapsCorrectly()
    {
        // Arrange
        var model = _fixture.Build<OrderModel>()
            .With(x => x.CustomAttributes, new List<CustomAttributeModel>
            {
                new CustomAttributeModel { Key = "Color", Value = "Red" },
                new CustomAttributeModel { Key = "Interior", Value = "Leather" },
                new CustomAttributeModel { Key = "Color", Value = "Red" } // Duplicated to test filter
            })
            .Create();

        // Act
        var result = _mapper.MapOrderModelToCommand(model);

        // Assert
        result.Should().NotBeNull();
        result.Pricing.Should().NotBeNull();
        result.CustomerInfo.Should().NotBeNull();
        result.CustomAttributes.Should().HaveCount(2); // Deduplicated
        result.CampaignId.Should().Be(model.CampaignId);
        result.CountrySource.Should().Be(model.CountrySource);
        result.MarketplaceId.Should().Be(model.MarketplaceId);
        result.MarketplaceOrderId.Should().Be(model.MarketplaceOrderId);
    }
}
