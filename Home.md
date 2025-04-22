Me adaptas el método que me has pasado:

        [Fact]
        public void ValidateMandatoryValues_With_InvalidBodyStyle_ShouldReturnError()
        {
            var command = CampaignCommandsFactory.GetCampaignCreateCommandToValidateValidValues();

            var validateValue = new ValidateValue(new MappingDictionary("ES", "CMS", new List<MappingDictionary.MappingValue>
            {
                new MappingDictionary.MappingValue
                {
                    Field = FieldType.body_style,
                    OriginValue = "bodyStyle",
                    Value = "bd_CMS"
                }
            }));

            var sut = new VehicleCommandValidatorHandler();

            // valid first
            var result = sut.ValidateMandatoryValues(command.Metadata.Vehicle, validateValue);
            result.Should().BeEmpty();

            // now make invalid
            command.Metadata.Vehicle.BodyStyle = "fake";

            result = sut.ValidateMandatoryValues(command.Metadata.Vehicle, validateValue);
            result.Should().ContainKey(nameof(command.Metadata.Vehicle.BodyStyle));
        }

Para que se adapte al que estoy haciendo:

        [Theory]
        [MemberData(nameof(GetMandatoryValuesToValidate))]
        public async Task ValidateMandatoryValues_With_InvalidBodyStyle_ShouldReturnError(VehicleCommand vehicleCommand, ValidateValue validationValues, int itemsSpected, string reason)
        {
            //Arrange
            var sut = new VehicleCommandValidatorHandler();

            // Act
            var result = await sut.ValidateMandatoryValues(vehicleCommand, validationValues);
            
            //Assert
            result.Count.Should().Be(itemsSpected, reason);
        }

        public static IEnumerable<object[]> GetMandatoryValuesToValidate()
        {
            
        }

Y poder pasarle un caso OK y uno KO de cada tipo?
Necesitaría modificar también el nombre del método para que vaya acorde a lo que hace