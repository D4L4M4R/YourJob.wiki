Ya lo tengo así:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { of } from 'rxjs';
import { By } from '@angular/platform-browser';
import { MatDialogModule } from '@angular/material/dialog';
import { FormsModule } from '@angular/forms';
import { CountriesComponent } from '../owners/countries/countries.component';
import { MarketplacesComponent } from '../owners/marketplaces/marketplaces.component';
import { Country, Marketplace, Owner } from '../owners/owner';
import { OwnersComponent } from '../owners/owners.component';
import { OwnersService } from '../owners/owners.service';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { ActivatedRoute } from '@angular/router';
import { MSAL_GUARD_CONFIG, MSAL_INSTANCE, MSAL_INTERCEPTOR_CONFIG, MsalService } from '@azure/msal-angular';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';

fdescribe('CarMarketplaceComponent', () => {
    let ownerComponent: OwnersComponent;
    let fixture: ComponentFixture<OwnersComponent>;
    let mockOwnerService;
    let OWNERS: Owner[] = []
    let COUNTRIES: Country[] = [];
    let MARKETPLACES: Marketplace[] = []

    beforeEach(async () => {
        OWNERS = [
            new Owner('SPAIN', 'ES'),
            new Owner('FRANCE', 'FR'),
            new Owner('GERMANY', 'DE')
        ]
        MARKETPLACES = [
            new Marketplace('ES', 'SPAIN MK', 'ES'),
            new Marketplace('ES', 'FRANCE MK', 'FR'),
            new Marketplace('ES', 'GERMANY MK', 'DE')
        ]
        COUNTRIES = [
            new Country('SPAIN C', 'ES', 'ES'),
            new Country('FRANCE C', 'ES', 'FR'),
            new Country('GERMANY C', 'ES', 'DE')
        ]
        mockOwnerService = jasmine.createSpyObj(['getOwners', 'getOwnersFromCache', 'getMarketplaces', 'getCountries']);

        //TODO return depending on the param?
        mockOwnerService.getOwners.and.returnValue(of(OWNERS));
        mockOwnerService.getOwnersFromCache.and.returnValue(of(OWNERS));
        mockOwnerService.getMarketplaces.and.returnValue(of(MARKETPLACES));
        mockOwnerService.getCountries.and.returnValue(of(COUNTRIES));

        await TestBed.configureTestingModule({
            declarations: [OwnersComponent, CountriesComponent, MarketplacesComponent],
            imports: [MatDialogModule, FormsModule],
            providers: [
                { provide: OwnersService, useValue: mockOwnerService },
                MsalService,
                {
                    provide: MSAL_INSTANCE,
                    useFactory: MSALInstanceFactory,
                },
                {
                    provide: MSAL_GUARD_CONFIG,
                    useFactory: MSALGuardConfigFactory,
                },
                {
                    provide: MSAL_INTERCEPTOR_CONFIG,
                    useFactory: MSALInterceptorConfigFactory,
                },
                {
                    provide: ActivatedRoute,
                    useValue: {
                        snapshot: {
                            params: {},
                            queryParams: {},
                            data: {},
                            url: []
                        }
                    }
                },
                provideHttpClient(withInterceptorsFromDi()),
                provideHttpClientTesting()
            ]

        })
            .compileComponents();

        fixture = TestBed.createComponent(OwnersComponent);
        ownerComponent = fixture.componentInstance;
        fixture.detectChanges();
    });

    it('should add each owner as a option in the select', () => {
        const select = fixture.debugElement.query(By.css('#ddlOwner')).nativeElement;

        //assert
        expect(select.options.length).toBe(OWNERS.length + 1);
        expect(ownerComponent.owners.length).toBe(OWNERS.length);

    });
    it('should populate countries component once the combo is changed', () => {

        //arrange
        const select = fixture.debugElement.query(By.css('#ddlOwner')).nativeElement;
        let countryComponent = fixture.debugElement.query(By.directive(CountriesComponent));

        expect(countryComponent.componentInstance).toBeDefined();
        expect((<CountriesComponent>countryComponent.componentInstance).countries.length).toBe(0);

        //act
        select.dispatchEvent(new Event('change'));
        fixture.detectChanges();

        //assert
        //After change owner, the component countries has countries
        expect((<CountriesComponent>countryComponent.componentInstance).countries[0].name).toEqual(COUNTRIES[0].name);

    });
    it('should call owner component assignCountry method once the country component assignCountry', () => {
        //arrange
        const select = fixture.debugElement.query(By.css('#ddlOwner')).nativeElement;
        let countryComponent = fixture.debugElement.query(By.directive(CountriesComponent));
        expect(countryComponent).toBeDefined();
        spyOn(ownerComponent, 'assignCountry');

        //act
        (<CountriesComponent>countryComponent.componentInstance).onCountryAssigned.emit('ES');
        //countryComponent.triggerEventHandler('onCountryAssigned', null)

        //assert
        expect(ownerComponent.assignCountry).toHaveBeenCalledWith('ES');

    });

    it('should call owner component assignCountry method once the country select changes', () => {
        //arrange
        let country: string = 'FR';
        const selectCountry = fixture.debugElement.query(By.css('#ddlCountry')).nativeElement;
        let countryComponent = fixture.debugElement.query(By.directive(CountriesComponent));
        expect(countryComponent).toBeDefined();
        spyOn(ownerComponent, 'assignCountry');
        var event = new Event('change');

        //act
        (<CountriesComponent>countryComponent.componentInstance).countries = COUNTRIES;
        fixture.detectChanges()

        //Select France
        let index = COUNTRIES.findIndex(x => x.code === country);
        selectCountry.options[index + 1].selected = true;

        //act
        selectCountry.dispatchEvent(event);
        fixture.detectChanges();

        //assert
        console.log(ownerComponent.countryId);
        expect(ownerComponent.assignCountry).toHaveBeenCalledWith(country);
    });

    it('should call owner component to init the countryId field once the country select changes', () => {
        //arrange
        let country: string = 'FR';
        const selectCountry = fixture.debugElement.query(By.css('#ddlCountry')).nativeElement;
        let countryComponent = fixture.debugElement.query(By.directive(CountriesComponent));
        expect(countryComponent).toBeDefined();
        var event = new Event('change');

        //act
        (<CountriesComponent>countryComponent.componentInstance).countries = COUNTRIES;
        fixture.detectChanges()

        //Select France
        let index = COUNTRIES.findIndex(x => x.code === country);
        // + 1 due to the select first option
        selectCountry.options[index + 1].selected = true;

        //act
        selectCountry.dispatchEvent(event);
        fixture.detectChanges();

        //assert
        console.log(ownerComponent.countryId);
        expect(ownerComponent.countryId).toEqual(country);
    });

    it('should call owner component assignMarketplace method once the marketplace component assignMarketplace', () => {
        //arrange
        const select = fixture.debugElement.query(By.css('#ddlOwner')).nativeElement;
        let marketplaceComponent = fixture.debugElement.query(By.directive(MarketplacesComponent));
        expect(marketplaceComponent).toBeDefined();
        spyOn(ownerComponent, 'assignMarketplace');

        //act
        (<MarketplacesComponent>marketplaceComponent.componentInstance).onMarketplaceAssigned.emit('ES');

        //assert
        expect(ownerComponent.assignMarketplace).toHaveBeenCalledWith('ES');

    });

    it('should call owner component assignMarketplace method once the marketplace select changes', () => {
        //arrange
        let marketplace: string = 'FR';
        const selectMarketplace = fixture.debugElement.query(By.css('#ddlMarketplace')).nativeElement;
        let marketplaceComponent = fixture.debugElement.query(By.directive(MarketplacesComponent));
        expect(marketplaceComponent).toBeDefined();
        spyOn(ownerComponent, 'assignMarketplace');
        var event = new Event('change');

        //act
        (<MarketplacesComponent>marketplaceComponent.componentInstance).marketplaces = MARKETPLACES;
        fixture.detectChanges()

        //Select France
        let index = MARKETPLACES.findIndex(x => x.code === marketplace);
        selectMarketplace.options[index + 1].selected = true;

        //act
        selectMarketplace.dispatchEvent(event);
        fixture.detectChanges();

        //assert
        console.log(ownerComponent.marketplaceId);
        expect(ownerComponent.assignMarketplace).toHaveBeenCalledWith(marketplace);
    });

    it('should call owner component to init the marketplaceId field once the marketplace select changes', () => {
        //arrange
        let marketplace: string = 'FR';
        const selectMarketplace = fixture.debugElement.query(By.css('#ddlMarketplace')).nativeElement;
        let marketplaceComponent = fixture.debugElement.query(By.directive(MarketplacesComponent));
        expect(marketplaceComponent).toBeDefined();
        var event = new Event('change');

        //act
        (<MarketplacesComponent>marketplaceComponent.componentInstance).marketplaces = MARKETPLACES;
        fixture.detectChanges()

        //Select France
        let index = MARKETPLACES.findIndex(x => x.code === marketplace);
        // + 1 due to the select first option
        selectMarketplace.options[index + 1].selected = true;

        //act
        selectMarketplace.dispatchEvent(event);
        fixture.detectChanges();

        //assert
        console.log(ownerComponent.marketplaceId);
        expect(ownerComponent.marketplaceId).toEqual(marketplace);
    });
});


Pero me da estos errores:

[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should call owner component assignMarketplace method once the marketplace select changes](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20call%20owner%20component%20assignMarketplace%20method%20once%20the%20marketplace%20select%20changes)
TypeError: Cannot read properties of undefined (reading 'subscribe')
    at new CountriesComponent (http://localhost:9876/_karma_webpack_/webpack:/src/app/shared/owners/countries/countries.component.ts:51:57)
    at NodeInjectorFactory.factory (ng:///CountriesComponent/ɵfac.js:4:10)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at instantiateAllDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12803:27)
    at createDirectivesInstances (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12199:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24360:9)
    at templateFn (ng:///OwnersComponent.js:83:36)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should call owner component to init the marketplaceId field once the marketplace select changes](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20call%20owner%20component%20to%20init%20the%20marketplaceId%20field%20once%20the%20marketplace%20select%20changes)
TypeError: Cannot read properties of undefined (reading 'subscribe')
    at new CountriesComponent (http://localhost:9876/_karma_webpack_/webpack:/src/app/shared/owners/countries/countries.component.ts:51:57)
    at NodeInjectorFactory.factory (ng:///CountriesComponent/ɵfac.js:4:10)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at instantiateAllDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12803:27)
    at createDirectivesInstances (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12199:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24360:9)
    at templateFn (ng:///OwnersComponent.js:83:36)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should call owner component to init the countryId field once the country select changes](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20call%20owner%20component%20to%20init%20the%20countryId%20field%20once%20the%20country%20select%20changes)
TypeError: Cannot read properties of undefined (reading 'subscribe')
    at new CountriesComponent (http://localhost:9876/_karma_webpack_/webpack:/src/app/shared/owners/countries/countries.component.ts:51:57)
    at NodeInjectorFactory.factory (ng:///CountriesComponent/ɵfac.js:4:10)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at instantiateAllDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12803:27)
    at createDirectivesInstances (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12199:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24360:9)
    at templateFn (ng:///OwnersComponent.js:83:36)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should call owner component assignCountry method once the country component assignCountry](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20call%20owner%20component%20assignCountry%20method%20once%20the%20country%20component%20assignCountry)
TypeError: Cannot read properties of undefined (reading 'subscribe')
    at new CountriesComponent (http://localhost:9876/_karma_webpack_/webpack:/src/app/shared/owners/countries/countries.component.ts:51:57)
    at NodeInjectorFactory.factory (ng:///CountriesComponent/ɵfac.js:4:10)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at instantiateAllDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12803:27)
    at createDirectivesInstances (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12199:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24360:9)
    at templateFn (ng:///OwnersComponent.js:83:36)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should add each owner as a option in the select](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20add%20each%20owner%20as%20a%20option%20in%20the%20select)
TypeError: Cannot read properties of undefined (reading 'subscribe')
    at new CountriesComponent (http://localhost:9876/_karma_webpack_/webpack:/src/app/shared/owners/countries/countries.component.ts:51:57)
    at NodeInjectorFactory.factory (ng:///CountriesComponent/ɵfac.js:4:10)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at instantiateAllDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12803:27)
    at createDirectivesInstances (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12199:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24360:9)
    at templateFn (ng:///OwnersComponent.js:83:36)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should call owner component assignCountry method once the country select changes](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20call%20owner%20component%20assignCountry%20method%20once%20the%20country%20select%20changes)
TypeError: Cannot read properties of undefined (reading 'subscribe')
    at new CountriesComponent (http://localhost:9876/_karma_webpack_/webpack:/src/app/shared/owners/countries/countries.component.ts:51:57)
    at NodeInjectorFactory.factory (ng:///CountriesComponent/ɵfac.js:4:10)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at instantiateAllDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12803:27)
    at createDirectivesInstances (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12199:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24360:9)
    at templateFn (ng:///OwnersComponent.js:83:36)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should call owner component assignMarketplace method once the marketplace component assignMarketplace](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20call%20owner%20component%20assignMarketplace%20method%20once%20the%20marketplace%20component%20assignMarketplace)
TypeError: Cannot read properties of undefined (reading 'subscribe')
    at new CountriesComponent (http://localhost:9876/_karma_webpack_/webpack:/src/app/shared/owners/countries/countries.component.ts:51:57)
    at NodeInjectorFactory.factory (ng:///CountriesComponent/ɵfac.js:4:10)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at instantiateAllDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12803:27)
    at createDirectivesInstances (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12199:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24360:9)
    at templateFn (ng:///OwnersComponent.js:83:36)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should populate countries component once the combo is changed](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20populate%20countries%20component%20once%20the%20combo%20is%20changed)
TypeError: Cannot read properties of undefined (reading 'subscribe')
    at new CountriesComponent (http://localhost:9876/_karma_webpack_/webpack:/src/app/shared/owners/countries/countries.component.ts:51:57)
    at NodeInjectorFactory.factory (ng:///CountriesComponent/ɵfac.js:4:10)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at instantiateAllDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12803:27)
    at createDirectivesInstances (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12199:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24360:9)
    at templateFn (ng:///OwnersComponent.js:83:36)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)