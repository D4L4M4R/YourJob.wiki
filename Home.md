Lo he cambiado para que quede así:

        public OrderStatusValidator()
        {
            RuleFor(x => x.PartnerOrder.OrderStatus).Must(BeCorrectStatus)
                .When(x => x.PartnerOrder != null)
                .WithErrorCode("OrderStatus")
                .WithMessage("Wrong Status");
        }

y me da este error en el test:


Message: 
System.NullReferenceException : NullReferenceException occurred when executing rule for p => p.PartnerOrder.Id. If this property can be null you should add a null check using a When condition
---- System.NullReferenceException : Object reference not set to an instance of an object.

  Stack Trace: 
PropertyRule`2.ValidateAsync(ValidationContext`1 context, Boolean useAsync, CancellationToken cancellation) line 152
AbstractValidator`1.ValidateInternalAsync(ValidationContext`1 context, Boolean useAsync, CancellationToken cancellation) line 246
AbstractValidator`1.Validate(ValidationContext`1 context) line 202
AbstractValidator`1.Validate(T instance) line 167
InsertPartnerOrderCommandValidatorTests.Validate_NullPartnerOrder_ShouldFail() line 67
RuntimeMethodHandle.InvokeMethod(Object target, Void** arguments, Signature sig, Boolean isConstructor)
MethodBaseInvoker.InvokeWithNoArgs(Object obj, BindingFlags invokeAttr)
----- Inner Stack Trace -----
lambda_method39(Closure, InsertPartnerOrderCommand)
<>c__DisplayClass1_0.<Create>b__0(T x) line 43
PropertyRule`2.ValidateAsync(ValidationContext`1 context, Boolean useAsync, CancellationToken cancellation) line 149