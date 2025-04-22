using Ald.Omega.Dispatcher.Application.Campaigns.CommandValidation;
using Ald.Omega.Dispatcher.Application.Tests.Factories;
using FluentAssertions;
using Omega.Business.Filters;
using Omega.Business.Validation;
using System.Collections.Generic;
using Xunit;

namespace Ald.Omega.Dispatcher.Application.Tests.CommandValidators
{
    public class CommandValidValuesTest_L0
    {
        [Fact]
        public void ValidateMandatoryValues_With_ValidMetadata_ShouldReturnNoErrors()
        {
            var command = CampaignCommandsFactory.GetCampaignCreateCommandToValidateValidValues();

            var validateValue = new ValidateValue(new MappingDictionary("ES", "CMS", new List<MappingDictionary.MappingValue>
            {
                new MappingDictionary.MappingValue
                {
                    Field = FieldType.offering_condition,
                    OriginValue = "oc_source",
                    Value = "oc_destination"
                }
            }));

            var sut = new MetadataCommandValidatorHandler(null); // ya no usamos Mediator aquí

            // act
            var result = sut.ValidateMandatoryValues(command.Metadata.Vehicle, validateValue);

            // assert
            result.Should().BeEmpty();
        }

        [Fact]
        public void ValidateMandatoryValues_With_InvalidBodyStyle_ShouldReturnError()
        {
            var command = CampaignCommandsFactory.GetCampaignCreateCommandToValidateValidValues();

            var validateValue = new ValidateValue(new MappingDictionary("ES", "CMS", new List<MappingDictionary.MappingValue>
            {
                new MappingDictionary.MappingValue
                {
                    Field
