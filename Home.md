Con ese cambio hay un test que me ha dejado de funcionar:

        [Theory]
        [MemberData(nameof(GetPricingCreateCommand.GetPricingCommandIndex), MemberType = typeof(GetPricingCreateCommand))]
        public void ValidatePricingCreateCommand(int i)
        {
            //Arrange
            var input = GetPricingCreateCommand.PricingCommandsUsesCases[i];
            var pricingCreateCommand = (PricingCreateCommand)input[0];
            var resultIsValidexpected = (bool)input[1];
            var errorCodeListExpected = (List<string>)input[2];
            var errorMessageListExpected = (List<string>)input[3];

            //Act
            var result = _pricingCreateCommandValidator.TestValidate(pricingCreateCommand);

            //Assert                     
            Assert.Equal(resultIsValidexpected, result.IsValid);
            if (result.Errors?.Any() ?? false)
            {
                for (int index = 0; index < errorMessageListExpected.Count; index++)
                {
                    Assert.Equal(result.Errors[index].ErrorCode, errorCodeListExpected[index].ToString());
                    Assert.Equal(result.Errors[index].ErrorMessage, errorMessageListExpected[index].ToString());
                }
            }
        }

            public static IEnumerable<object[]> GetPricingCommandIndex
            {
                get
                {
                    List<object[]> tmp = new List<object[]>();
                    for (int i = 0; i < PricingCommandsUsesCases.Count; i++)
                        tmp.Add(new object[] { i });
                    return tmp;
                }
            }

Este es el error:

Message: 
Assert.Equal() Failure: Strings differ
                       ↓ (pos 12)
Expected: "Sale prices Type cannot be duplicated."
Actual:   "Sale prices type cannot be duplicated."
                       ↑ (pos 12)

  Stack Trace: 
PricingCreateCommandValidatorTest_L0.ValidatePricingCreateCommand(Int32 i) line 169
InvokeStub_PricingCreateCommandValidatorTest_L0.ValidatePricingCreateCommand(Object, Span`1)
MethodBaseInvoker.InvokeWithOneArg(Object obj, BindingFlags invokeAttr, Binder binder, Object[] parameters, CultureInfo culture)
