Me puedes adaptar estos dos tests que llaman al Handle para que llamen a ValidateMandatoryValues?

using Ald.Omega.Dispatcher.Application.Campaigns.CommandValidation;
using Ald.Omega.Dispatcher.Application.Tests.Factories;
using FluentAssertions;
using MediatR;
using Moq;
using Omega.Business.Filters;
using Omega.Business.Validation;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.Application.Tests.CommandValidators
{
    public class CommandValidValuesTest_L0
    {
        [Fact]
        public async Task MetadataCommandValidationHandle_With_ValidationsErrors_ShouldReturnErrors()
        {
            Mock<IMediator> mediatrMock = new Mock<IMediator>();
            mediatrMock.Setup(m =>
                m.Send(It.IsAny<VehicleValidationCommand>(),
                    It.IsAny<CancellationToken>())).ReturnsAsync(new Dictionary<string, List<string>>());

            var command = CampaignCommandsFactory.GetCampaignCreateCommandToValidateValidValues();

            var validateValue = new ValidateValue(new MappingDictionary("ES","CMS",new List<MappingDictionary.MappingValue>()
            {                
                new MappingDictionary.MappingValue()
                {
                    Field = FieldType.offering_condition,
                    OriginValue = "oc_source",
                    Value = "oc_destination"
                }
            }));
            var sut = new MetadataCommandValidatorHandler(mediatrMock.Object);
            var validationCommand = new MetadataValidationCommand(command.Metadata, validateValue);
            // act
            var result = await sut.Handle(validationCommand);
            // assert
            result.Count.Should().Be(0);

            //arrange
            command.Metadata.ConditionType = "fake";
            validationCommand = new MetadataValidationCommand(command.Metadata, validateValue);
            // act
            result = await sut.Handle(validationCommand);
            // assert            
            result.Count.Should().Be(1);
        }


        [Fact]
        public async Task VehicleCommandValidationHandle_With_ValidationsErrors_ShouldReturnErrors()
        {
            //arrange
            var command = CampaignCommandsFactory.GetCampaignCreateCommandToValidateValidValues();

            var validateValue = new ValidateValue(new MappingDictionary("ES", "CMS", new List<MappingDictionary.MappingValue>()
            {
                new MappingDictionary.MappingValue()
                {
                    Field = FieldType.body_style,
                    OriginValue = "bodyStyle",
                    Value = "bd_CMS"
                }
            }));
            var sut = new VehicleCommandValidatorHandler();
            var validationCommand = new VehicleValidationCommand(command.Metadata.Vehicle, validateValue);
            // act
            var result = await sut.Handle(validationCommand);
            // assert
            result.Count.Should().Be(0);

            //arrange
            command.Metadata.Vehicle.BodyStyle = "fake";
            validationCommand = new VehicleValidationCommand(command.Metadata.Vehicle, validateValue);
            // act
            result = await sut.Handle(validationCommand);
            // assert
            result.Count.Should().Be(1);
        }
    }
}

No quiero modificar nada más que lo justo para que sea equivalente.