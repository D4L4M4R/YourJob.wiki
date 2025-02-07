En el segundo test, en la línea:

spyOn(component, 'openGenericConfirmDialog').and.returnValue(of(true));

Tengo estos dos errores:

Argument of type '"openGenericConfirmDialog"' is not assignable to parameter of type 'never'.ts(2345)

Argument of type 'Observable<boolean>' is not assignable to parameter of type 'never'.ts(2345)