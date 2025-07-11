Y ahora este componente:

import { Component, OnInit, Output, EventEmitter, Input, OnDestroy } from '@angular/core';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { MatDialog } from '@angular/material/dialog';
import { SimpleDialogComponent } from '../simple-dialog/simple-dialog.component';
import { Subscription } from 'rxjs';
import { CarMarketplaceService } from './carMarketplace.service';
import { Marketplace } from '../owners/owner';
import { PartnersService } from 'src/app/partners/partners.service';
import { OwnersService } from '../owners/owners.service';

@Component({
  selector: 'pm-carMarketplace',
  templateUrl: './carMarketplace.component.html'
})
export class CarMarketplaceComponent implements OnInit, OnDestroy {
  @Input() showMarketplaces: boolean = true;
  @Input() useMarketplaceId: boolean = false;
  @Output() onDataPopulated = new EventEmitter();

  carmarketplaceId: string = '';
  carMarketplaces: Marketplace[] = [];

  marketplaceId: string = '';
  marketplaces: Marketplace[] = [];

  sub!: Subscription;
  subMarketplaces!: Subscription;
  loading:boolean = false;

  constructor(public dialog: MatDialog, 
    private carMarketplaceService: CarMarketplaceService, 
    private partnersService: PartnersService, 
    private ownerService : OwnersService) { }

  ngOnInit(): void {
    this.getCarmarketplacesList();
  }

  onLoadError(error: EntityTrackerError): void {
    console.log(error);
    this.loading = false;
    this.openDialog('0', '0', error.friendlyMessage!);
  }

  openDialog(enterAnimationDuration: string, exitAnimationDuration: string, message: string): void {
    this.dialog.open(SimpleDialogComponent, {
      data: message
    });
  }

  assignMarketplace($event: string) {
    this.marketplaceId = $event;
    this.parentNewCriteriaEvent();
  }

  onChange($event: Event) {
    if (this.showMarketplaces) {
      this.getMarketplaces();
    }
    this.parentNewCriteriaEvent();
  }

  getCarmarketplacesList() {
    this.loading = true;
    setTimeout(() => {
      this.sub = this.carMarketplaceService.GetCarmarketplacesList().subscribe(
        {
          next: (data: Marketplace[] | EntityTrackerError) => 
          { 
            this.carMarketplaces = <Marketplace[]>data; 
            //Send event to the marketplace component to set the marketplace in the combo
          this.ownerService.onMarketplaceChanged('',[]);
            this.loading = false;
          },
          error: (error: EntityTrackerError) => this.onLoadError(error)
        });
    }, 1000);
  }

  getMarketplaces() {
    let type = this.carmarketplaceId.split("$")[1];

    this.subMarketplaces = this.carMarketplaceService.MapCombo(type).subscribe({
      next: (response) => {
        this.marketplaces = <Marketplace[]>response;
         //Send event to the country component to set the country in the combo
         this.ownerService.onMarketplaceChanged('',this.marketplaces);
      },
      error: (error: EntityTrackerError) => this.onLoadError(error)
    })

  }

  parentNewCriteriaEvent() {
    this.onDataPopulated.next({ carmarketplaceId: this.carmarketplaceId, marketplaceId: this.marketplaceId });
  }

  ngOnDestroy(): void {
    if (this.sub!=undefined)
      this.sub.unsubscribe();
    if(this.subMarketplaces)    
      this.subMarketplaces.unsubscribe();    
  }
}


Tengo estos tests:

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
                provideHttpClient(withInterceptorsFromDi()),
                provideHttpClientTesting(),
            ]
            //schemas: [NO_ERRORS_SCHEMA]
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


Pero algo no está bien y no sé qué es porque me da estos errores:

[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should call owner component assignCountry method once the country select changes](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20call%20owner%20component%20assignCountry%20method%20once%20the%20country%20select%20changes)
NullInjectorError: R3InjectorError(DynamicTestModule)[ActivatedRoute -> ActivatedRoute]: 
  NullInjectorError: No provider for ActivatedRoute!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'ActivatedRoute', 'ActivatedRoute' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at ChainedInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5454:36)
    at lookupTokenUsingModuleInjector (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5807:39)
    at getOrCreateInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5855:12)
    at ɵɵdirectiveInject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:11933:19)
    at NodeInjectorFactory.factory (ng:///OwnersComponent/ɵfac.js:6:7)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at createRootComponent (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:16916:35)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should call owner component assignMarketplace method once the marketplace component assignMarketplace](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20call%20owner%20component%20assignMarketplace%20method%20once%20the%20marketplace%20component%20assignMarketplace)
NullInjectorError: R3InjectorError(DynamicTestModule)[ActivatedRoute -> ActivatedRoute]: 
  NullInjectorError: No provider for ActivatedRoute!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'ActivatedRoute', 'ActivatedRoute' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at ChainedInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5454:36)
    at lookupTokenUsingModuleInjector (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5807:39)
    at getOrCreateInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5855:12)
    at ɵɵdirectiveInject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:11933:19)
    at NodeInjectorFactory.factory (ng:///OwnersComponent/ɵfac.js:6:7)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at createRootComponent (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:16916:35)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should add each owner as a option in the select](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20add%20each%20owner%20as%20a%20option%20in%20the%20select)
NullInjectorError: R3InjectorError(DynamicTestModule)[ActivatedRoute -> ActivatedRoute]: 
  NullInjectorError: No provider for ActivatedRoute!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'ActivatedRoute', 'ActivatedRoute' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at ChainedInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5454:36)
    at lookupTokenUsingModuleInjector (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5807:39)
    at getOrCreateInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5855:12)
    at ɵɵdirectiveInject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:11933:19)
    at NodeInjectorFactory.factory (ng:///OwnersComponent/ɵfac.js:6:7)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at createRootComponent (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:16916:35)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should populate countries component once the combo is changed](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20populate%20countries%20component%20once%20the%20combo%20is%20changed)
NullInjectorError: R3InjectorError(DynamicTestModule)[ActivatedRoute -> ActivatedRoute]: 
  NullInjectorError: No provider for ActivatedRoute!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'ActivatedRoute', 'ActivatedRoute' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at ChainedInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5454:36)
    at lookupTokenUsingModuleInjector (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5807:39)
    at getOrCreateInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5855:12)
    at ɵɵdirectiveInject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:11933:19)
    at NodeInjectorFactory.factory (ng:///OwnersComponent/ɵfac.js:6:7)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at createRootComponent (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:16916:35)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should call owner component to init the marketplaceId field once the marketplace select changes](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20call%20owner%20component%20to%20init%20the%20marketplaceId%20field%20once%20the%20marketplace%20select%20changes)
NullInjectorError: R3InjectorError(DynamicTestModule)[ActivatedRoute -> ActivatedRoute]: 
  NullInjectorError: No provider for ActivatedRoute!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'ActivatedRoute', 'ActivatedRoute' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at ChainedInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5454:36)
    at lookupTokenUsingModuleInjector (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5807:39)
    at getOrCreateInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5855:12)
    at ɵɵdirectiveInject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:11933:19)
    at NodeInjectorFactory.factory (ng:///OwnersComponent/ɵfac.js:6:7)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at createRootComponent (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:16916:35)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should call owner component assignCountry method once the country component assignCountry](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20call%20owner%20component%20assignCountry%20method%20once%20the%20country%20component%20assignCountry)
NullInjectorError: R3InjectorError(DynamicTestModule)[ActivatedRoute -> ActivatedRoute]: 
  NullInjectorError: No provider for ActivatedRoute!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'ActivatedRoute', 'ActivatedRoute' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at ChainedInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5454:36)
    at lookupTokenUsingModuleInjector (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5807:39)
    at getOrCreateInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5855:12)
    at ɵɵdirectiveInject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:11933:19)
    at NodeInjectorFactory.factory (ng:///OwnersComponent/ɵfac.js:6:7)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at createRootComponent (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:16916:35)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should call owner component assignMarketplace method once the marketplace select changes](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20call%20owner%20component%20assignMarketplace%20method%20once%20the%20marketplace%20select%20changes)
NullInjectorError: R3InjectorError(DynamicTestModule)[ActivatedRoute -> ActivatedRoute]: 
  NullInjectorError: No provider for ActivatedRoute!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'ActivatedRoute', 'ActivatedRoute' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at ChainedInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5454:36)
    at lookupTokenUsingModuleInjector (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5807:39)
    at getOrCreateInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5855:12)
    at ɵɵdirectiveInject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:11933:19)
    at NodeInjectorFactory.factory (ng:///OwnersComponent/ɵfac.js:6:7)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at createRootComponent (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:16916:35)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should call owner component to init the countryId field once the country select changes](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20call%20owner%20component%20to%20init%20the%20countryId%20field%20once%20the%20country%20select%20changes)
NullInjectorError: R3InjectorError(DynamicTestModule)[ActivatedRoute -> ActivatedRoute]: 
  NullInjectorError: No provider for ActivatedRoute!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'ActivatedRoute', 'ActivatedRoute' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at ChainedInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5454:36)
    at lookupTokenUsingModuleInjector (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5807:39)
    at getOrCreateInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5855:12)
    at ɵɵdirectiveInject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:11933:19)
    at NodeInjectorFactory.factory (ng:///OwnersComponent/ɵfac.js:6:7)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at createRootComponent (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:16916:35)