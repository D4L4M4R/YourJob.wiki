El test:

  it('should set countryId, countries and emit onCountryAssigned when data is received', () => {
    const spyEmit = spyOn(component.onCountryAssigned, 'next');
    const testData = {
      countryId: 'ES',
      countries: [{ code: 'ES', name: 'Spain' }] as Country[]
    };

    countryChanged$.next(testData);

    expect(component.countryId).toBe('ES');
    expect(component.countries).toEqual(testData.countries);
    expect(spyEmit).toHaveBeenCalledWith('ES');
  });

Me dice esto:

[CountriesComponent](http://localhost:9876/context.html?spec=CountriesComponent) > [should set countryId, countries and emit onCountryAssigned when data is received](http://localhost:9876/context.html?spec=CountriesComponent%20should%20set%20countryId%2C%20countries%20and%20emit%20onCountryAssigned%20when%20data%20is%20received)
Error: NG0301: Export of name 'ngModel' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///CountriesComponent.js:33:5)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:171