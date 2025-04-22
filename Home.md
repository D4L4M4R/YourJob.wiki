Vale, al final ha quedado así y el test pasa:

        [Theory]
        [MemberData(nameof(GetMandatoryValuesToValidate))]
        public async Task ValidateMandatoryValues_Should_Return_ExpectedErrors(
                                        VehicleCommand vehicleCommand,
                                        ValidateValue validationValues,
                                        int itemsExpected,
                                        string reason)
        {
            // Arrange
            var sut = new VehicleCommandValidatorHandler();

            // Act
            var result = await sut.ValidateMandatoryValues(vehicleCommand, validationValues);

            // Assert
            result.Count.Should().Be(itemsExpected, reason);
        }

        public static IEnumerable<object[]> GetMandatoryValuesToValidate()
        {
            var vehicleSKUCommand = new VehicleSKUCommand(vehicleId: "0", vin: "-", plateNumber: null);

            var mapping = new List<MappingDictionary.MappingValue>
            {
                new MappingDictionary.MappingValue
                {
                    Field = FieldType.body_style,
                    OriginValue = "bodyStyle",
                    Value = "bd_CMS"
                },
                new MappingDictionary.MappingValue
                {
                    Field = FieldType.brand,
                    OriginValue = "FORD",
                    Value = "FORD"
                }
            };

            var validateValue = new ValidateValue(new MappingDictionary("ES", "CMS", mapping));

            // bodyStyle OK
            var validBodyStyleVehicle = VehicleCommandFactory.GetVehicleCommand();
            validBodyStyleVehicle.BodyStyle = "bodyStyle";
            yield return new object[]
            {
                validBodyStyleVehicle,
                validateValue,
                0,
                "Should return no errors when BodyStyle is valid"
            };

            // bodyStyle KO
            var invalidBodyStyleVehicle = VehicleCommandFactory.GetVehicleCommand();
            invalidBodyStyleVehicle.BodyStyle = "fake";
            yield return new object[]
            {
                invalidBodyStyleVehicle,
                validateValue,
                1,
                "Should return error when BodyStyle is invalid"
            };

            // Brand OK
            var validBrandVehicle = VehicleCommandFactory.GetVehicleCommand();
            validBrandVehicle.BodyStyle = "bodyStyle";
            validBrandVehicle.Brand = "FORD";
            yield return new object[]
            {
                validBrandVehicle,
                validateValue,
                0,
                "Should return no errors when Brand is valid"
            };

            // Brand KO
            var invalidBrandVehicle = VehicleCommandFactory.GetVehicleCommand();
            invalidBrandVehicle.BodyStyle = "bodyStyle";
            invalidBrandVehicle.Brand = "fakeBrand";
            yield return new object[]
            {
                invalidBrandVehicle,
                validateValue,
                1,
                "Should return error when Brand is invalid"
            };
        }


Me puedes hacer algo parecido para comprobar cada valor de:

        internal async Task<Dictionary<string, List<string>>> ValidateMandatoryUnitPairs(VehicleCommand command, ValidateValue validationValues)
        {
            var result = new Dictionary<string, List<string>>();

            if (command.ItemHeight.HasValue || command.ItemLength.HasValue || command.ItemWidth.HasValue)
            {
                if (string.IsNullOrWhiteSpace(command.ItemDimensionsUnitOfMeasure))
                {
                    result.AddItem(nameof(command.ItemDimensionsUnitOfMeasure), "ItemDimensionsUnitOfMeasure is required when any of ItemHeight, ItemLength or ItemWidth are defined.");
                }
            }

            if (command.ItemWeight.HasValue)
            {
                if (string.IsNullOrWhiteSpace(command.ItemWeightUnitOfMeasure))
                {
                    result.AddItem(nameof(command.ItemWeightUnitOfMeasure), "ItemWeightUnitOfMeasure is required when ItemWeight is defined.");
                }
            }

            if (command.CO2Emission.HasValue)
            {
                if (string.IsNullOrWhiteSpace(command.CO2EmissionUnitOfMeasure))
                {
                    result.AddItem(nameof(command.CO2EmissionUnitOfMeasure), "CO2EmissionUnitOfMeasure is required when CO2Emission is defined.");
                }
            }

            if (command.FuelEconomyCity.HasValue)
            {
                if (string.IsNullOrWhiteSpace(command.FuelEconomyCityUnitOfMeasure))
                {
                    result.AddItem(nameof(command.FuelEconomyCityUnitOfMeasure), "FuelEconomyCityUnitOfMeasure is required when FuelEconomyCity is defined.");
                }
            }

            if (command.FuelEconomyCombined.HasValue)
            {
                if (string.IsNullOrWhiteSpace(command.FuelEconomyCombinedUnitOfMeasure))
                {
                    result.AddItem(nameof(command.FuelEconomyCombinedUnitOfMeasure), "FuelEconomyCombinedUnitOfMeasure is required when FuelEconomyCombined is defined.");
                }
            }

            if (command.FuelEconomyHighway.HasValue)
            {
                if (string.IsNullOrWhiteSpace(command.FuelEconomyHighwayUnitOfMeasure))
                {
                    result.AddItem(nameof(command.FuelEconomyHighwayUnitOfMeasure), "FuelEconomyHighwayUnitOfMeasure is required when FuelEconomyHighway is defined.");
                }
            }

            if (!string.IsNullOrWhiteSpace(command.ServiceHistory))
            {
                if (!validationValues.IsValid(FieldType.location, command.ServiceHistory, out var error))
                {
                    result.AddItem(nameof(command.ServiceHistory), error);
                }
            }

            return await Task.FromResult(result);
        }