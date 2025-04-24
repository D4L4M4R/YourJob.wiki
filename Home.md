using Ald.Omega.Dispatcher.Application.Campaigns;
using Ald.Omega.Dispatcher.Application.Campaigns.CampaignValidation;
using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Ald.Omega.Dispatcher.Domain.Views;
using FluentAssertions;
using FluentValidation.TestHelper;
using Moq;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Threading.Tasks;
using Xunit;
using static Ald.Omega.Dispatcher.Application.Campaigns.MetadataCommand;

namespace Ald.Omega.Dispatcher.Application.Tests.CommandValidators
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class RestrictionCommandValidatorTest_L0
    {
        private const string _defaultOwner = "ES";
        private const string _defaultLocation = "ES-es";
        protected const string carPrefix = "I18NItems[0].Car.";

        private RestrictionCommandValidator _restrictionCommandValidator;
        private Mock<IMarketplaceDelegationRepository> _mkDelegationRepository;

        private List<CustomAttributeCommand> customAttributes;

        public RestrictionCommandValidatorTest_L0()
        {
            _mkDelegationRepository = new Mock<IMarketplaceDelegationRepository>();
            _restrictionCommandValidator = new RestrictionCommandValidator(_mkDelegationRepository.Object);
            customAttributes = new List<CustomAttributeCommand>();
        }

        [Fact]
        public async Task ValidateMarketplaceRestrictionsAsync_Should_ReturnErrors_When_RequiredFields_AreNull()
        {
            // Arrange
            var marketplaces = new List<string> { "LDA" };
            var restrictionsToCheck = new Dictionary<FieldTypeRestrictionValuesEnum, string>
            {
                { FieldTypeRestrictionValuesEnum.NumberOfDoors, null },
                { FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats, null },
            };

            var dbRestrictions = new Dictionary<string, IEnumerable<RestrictionView>>
            {
                {
                    "LDA", 
                    new List<RestrictionView>
                    {
                        new RestrictionView { 
                            Code = FieldTypeRestrictionValuesEnum.NumberOfDoors.GetHashCode(), 
                            Name = FieldTypeRestrictionValuesEnum.NumberOfDoors.ToString(), 
                            Required = true 
                        },
                        new RestrictionView { 
                            Code = FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats.GetHashCode(), 
                            Name = FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats.ToString(), 
                            Required = false 
                        },
                    }
                }
            };

            _mkDelegationRepository
                .Setup(x => x.GetMarketplaceRestrictions(marketplaces, _defaultOwner))
                .Returns(dbRestrictions);

            var validator = new RestrictionCommandValidator(_mkDelegationRepository.Object);
            var restrictionCommand = new RestrictionCommand(marketplaces, restrictionsToCheck, _defaultOwner, _defaultLocation, customAttributes);

            // Act
            var result = await validator.TestValidateAsync(restrictionCommand);

            // Assert
            result.IsValid.Should().BeFalse();
            result.Errors.Should().HaveCount(1);
            result.Errors.Any(e => e.ErrorCode == $"{carPrefix}{FieldTypeRestrictionValuesEnum.NumberOfDoors.ToString()}").Should().BeTrue();
            result.Errors.Any(e => e.ErrorCode == $"{carPrefix}{FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats.ToString()}").Should().BeFalse();
        }

        [Fact]
        public async Task ValidateMarketplaceRestrictionsAsync_Should_BeValid_When_AllRequiredFields_AreFilled()
        {
            // Arrange
            var marketplaces = new List<string> { "LDA" };
            var restrictionsToCheck = new Dictionary<FieldTypeRestrictionValuesEnum, string>
            {
                { FieldTypeRestrictionValuesEnum.NumberOfDoors, "5" },
                { FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats, "5" }
            };

            var dbRestrictions = new Dictionary<string, IEnumerable<RestrictionView>>
            {
                {
                    "LDA",
                    new List<RestrictionView>
                    {
                        new RestrictionView {
                            Code = FieldTypeRestrictionValuesEnum.NumberOfDoors.GetHashCode(),
                            Name = FieldTypeRestrictionValuesEnum.NumberOfDoors.ToString(),
                            Required = true
                        },
                        new RestrictionView {
                            Code = FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats.GetHashCode(),
                            Name = FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats.ToString(),
                            Required = false
                        },
                    }
                }
            };

            _mkDelegationRepository
                .Setup(x => x.GetMarketplaceRestrictions(marketplaces, _defaultOwner))
                .Returns(dbRestrictions);

            var validator = new RestrictionCommandValidator(_mkDelegationRepository.Object);
            var restrictionCommand = new RestrictionCommand(marketplaces, restrictionsToCheck, _defaultOwner, _defaultLocation, customAttributes);

            // Act
            var result = await validator.TestValidateAsync(restrictionCommand);

            // Assert
            result.IsValid.Should().BeTrue();
            result.Errors.Should().BeEmpty();
        }

        [Fact]
        public async Task ValidateMarketplaceRestrictionsAsync_Should_ReturnError_When_RequiredField_IsEmpty()
        {
            // Arrange
            var marketplaces = new List<string> { "LDA" };
            var restrictionsToCheck = new Dictionary<FieldTypeRestrictionValuesEnum, string>
            {
                { FieldTypeRestrictionValuesEnum.NumberOfDoors, string.Empty },
                { FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats, "5" }
            };

            var dbRestrictions = new Dictionary<string, IEnumerable<RestrictionView>>
            {
                {
                    "LDA",
                    new List<RestrictionView>
                    {
                        new RestrictionView {
                            Code = FieldTypeRestrictionValuesEnum.NumberOfDoors.GetHashCode(),
                            Name = FieldTypeRestrictionValuesEnum.NumberOfDoors.ToString(),
                            Required = true
                        },
                        new RestrictionView {
                            Code = FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats.GetHashCode(),
                            Name = FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats.ToString(),
                            Required = false
                        },
                    }
                }
            };

            _mkDelegationRepository
                .Setup(x => x.GetMarketplaceRestrictions(marketplaces, _defaultOwner))
                .Returns(dbRestrictions);

            var validator = new RestrictionCommandValidator(_mkDelegationRepository.Object);
            var restrictionCommand = new RestrictionCommand(marketplaces, restrictionsToCheck, _defaultOwner, _defaultLocation, customAttributes);

            // Act
            var result = await validator.TestValidateAsync(restrictionCommand);

            // Assert
            result.IsValid.Should().BeFalse();
            result.Errors.Should().ContainSingle();
            result.Errors[0].ErrorCode.Should().Be($"{carPrefix}{FieldTypeRestrictionValuesEnum.NumberOfDoors.ToString()}");
            result.Errors[0].ErrorMessage.Should().Contain($"{FieldTypeRestrictionValuesEnum.NumberOfDoors.ToString()} is required");
        }

        [Fact]
        public async Task ValidateMarketplaceRestrictionsAsync_Should_ReturnError_When_RequiredLocation_IsEmpty()
        {
            // Arrange
            var location = string.Empty;

            var marketplaces = new List<string> { "LDA" };
            var restrictionsToCheck = new Dictionary<FieldTypeRestrictionValuesEnum, string>
            {
                { FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats, "5" }
            };

            var dbRestrictions = new Dictionary<string, IEnumerable<RestrictionView>>
            {
                {
                    "LDA",
                    new List<RestrictionView>
                    {
                        new RestrictionView {
                            Code = FieldTypeRestrictionValuesEnum.Location.GetHashCode(),
                            Name = FieldTypeRestrictionValuesEnum.Location.ToString(),
                            Required = true
                        },
                        new RestrictionView {
                            Code = FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats.GetHashCode(),
                            Name = FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats.ToString(),
                            Required = false
                        },
                    }
                }
            };

            _mkDelegationRepository
                .Setup(x => x.GetMarketplaceRestrictions(marketplaces, _defaultOwner))
                .Returns(dbRestrictions);

            var validator = new RestrictionCommandValidator(_mkDelegationRepository.Object);
            var restrictionCommand = new RestrictionCommand(marketplaces, restrictionsToCheck, _defaultOwner, location, customAttributes);

            // Act
            var result = await validator.TestValidateAsync(restrictionCommand);

            // Assert
            result.IsValid.Should().BeFalse();
            result.Errors.Should().ContainSingle();
            result.Errors[0].ErrorCode.Should().Be(FieldTypeRestrictionValuesEnum.Location.ToString());
            result.Errors[0].ErrorMessage.Should().Contain($"{FieldTypeRestrictionValuesEnum.Location.ToString()} is required");
        }

        [Fact]
        public async Task ValidateMarketplaceRestrictionsAsync_Should_BeValid_When_Location_IsEmpty_AndNotRequired()
        {
            // Arrange
            var location = string.Empty;

            var marketplaces = new List<string> { "LDA" };
            var restrictionsToCheck = new Dictionary<FieldTypeRestrictionValuesEnum, string>
            {
                { FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats, "5" }
            };

            var dbRestrictions = new Dictionary<string, IEnumerable<RestrictionView>>
            {
                {
                    "LDA",
                    new List<RestrictionView>
                    {
                        new RestrictionView {
                            Code = FieldTypeRestrictionValuesEnum.Location.GetHashCode(),
                            Name = FieldTypeRestrictionValuesEnum.Location.ToString(),
                            Required = false
                        },
                        new RestrictionView {
                            Code = FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats.GetHashCode(),
                            Name = FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats.ToString(),
                            Required = false
                        },
                    }
                }
            };

            _mkDelegationRepository
                .Setup(x => x.GetMarketplaceRestrictions(marketplaces, _defaultOwner))
                .Returns(dbRestrictions);

            var validator = new RestrictionCommandValidator(_mkDelegationRepository.Object);
            var restrictionCommand = new RestrictionCommand(marketplaces, restrictionsToCheck, _defaultOwner, location, customAttributes);

            // Act
            var result = await validator.TestValidateAsync(restrictionCommand);

            // Assert
            result.IsValid.Should().BeTrue();
            result.Errors.Should().BeEmpty();
        }

        [Fact]
        public async Task ValidateMarketplaceRestrictionsAsync_Should_BeValid_When_Location_IsEmpty_AndNotIn_RestrictionsDB()
        {
            // Arrange
            var location = string.Empty;

            var marketplaces = new List<string> { "LDA" };
            var restrictionsToCheck = new Dictionary<FieldTypeRestrictionValuesEnum, string>
            {
                { FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats, "5" }
            };

            var dbRestrictions = new Dictionary<string, IEnumerable<RestrictionView>>
            {
                {
                    "LDA",
                    new List<RestrictionView>
                    {
                        new RestrictionView {
                            Code = FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats.GetHashCode(),
                            Name = FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats.ToString(),
                            Required = false
                        },
                    }
                }
            };

            _mkDelegationRepository
                .Setup(x => x.GetMarketplaceRestrictions(marketplaces, _defaultOwner))
                .Returns(dbRestrictions);

            var validator = new RestrictionCommandValidator(_mkDelegationRepository.Object);
            var restrictionCommand = new RestrictionCommand(marketplaces, restrictionsToCheck, _defaultOwner, location, customAttributes);

            // Act
            var result = await validator.TestValidateAsync(restrictionCommand);

            // Assert
            result.IsValid.Should().BeTrue();
            result.Errors.Should().BeEmpty();
        }
    }
}
