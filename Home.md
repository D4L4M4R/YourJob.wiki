En el beforeach, en
      spyOn(component, 'openDialog');
Me dice esto:
Argument of type '"openDialog"' is not assignable to parameter of type 'never'.ts(2345)

y en el test 'should call deleteResource and refresh list on confirmation' 
en la línea:
expect(component.openDialog).toHaveBeenCalledWith('Resource abc123 deleted correctly');
me dice esto:
Property 'openDialog' is protected and only accessible within class 'ComponentBase' and its subclasses.ts(2445)