Tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { MatDialogModule } from '@angular/material/dialog';
import { RouterTestingModule } from '@angular/router/testing';
import { of } from 'rxjs';
import { MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG, MsalService } from '@azure/msal-angular';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { DatePipe } from '@angular/common';
import { MatPaginatorModule, PageEvent } from '@angular/material/paginator';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { SharedModule } from 'src/app/shared/shared.module';
import { MatTableModule } from '@angular/material/table';
import { MatDatepickerModule } from '@angular/material/datepicker';
import { MatSelectModule } from '@angular/material/select';
import { MatNativeDateModule } from '@angular/material/core';
import { MatIconModule } from '@angular/material/icon';
import { MatSortModule } from '@angular/material/sort';
import { MatTabsModule } from '@angular/material/tabs';
import { MatInputModule } from '@angular/material/input';
import { MatCheckboxModule } from '@angular/material/checkbox';
import { MatAutocompleteModule } from '@angular/material/autocomplete';
import { MatExpansionModule } from '@angular/material/expansion';
import { MatFormFieldModule } from '@angular/material/form-field';
import { PaginatedStockReport, StockReport, StockReportCriteria } from './stockReport';
import { StockReportComponent } from './stockReport.component';
import { StockReportService } from './stockReport.service';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';

fdescribe('StockReportComponent', () => {

    let stockReport: StockReport[] = [];

    let stock = new StockReport();
    stock.CampaignName = "CampaignName";
    stock.CampaignSKU = "CampaignSKU";
    stock.CampaignStatus = "CampaignStatus";
    stock.CampaignStock = 1;
    stock.GroupSKU = "GroupSKU";
    stock.Id = "Id";
    stock.OmegaId = "OmegaId";

    stockReport.push(stock);

    let paginatedStockReport = new PaginatedStockReport();
    paginatedStockReport.results = stockReport;

    let component: StockReportComponent;
    let fixture: ComponentFixture<StockReportComponent>;
    let mockedTypedService: StockReportService;

    beforeEach(async () => {

        mockedTypedService = jasmine.createSpyObj(['criteriaChanged', 'reportRequested']);
        mockedTypedService.stockReportSearch$ = of(paginatedStockReport);
        mockedTypedService.report$ = of("");


        await TestBed.configureTestingModule({
            declarations: [StockReportComponent],
            imports: [MatDialogModule, FormsModule, ReactiveFormsModule, RouterTestingModule, MatPaginatorModule, BrowserAnimationsModule,
                SharedModule, ReactiveFormsModule, MatTableModule, MatPaginatorModule, MatDatepickerModule, MatSelectModule, MatNativeDateModule, MatIconModule,
                MatSortModule, MatTabsModule, MatInputModule, MatAutocompleteModule, MatExpansionModule, MatFormFieldModule, MatDialogModule, MatCheckboxModule],
            providers: [
                {
                    provide: StockReportService, useValue: mockedTypedService
                },
                DatePipe,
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
                provideHttpClient(withInterceptorsFromDi()),
                provideHttpClientTesting()
            ]
        })
            .compileComponents();

        fixture = TestBed.createComponent(StockReportComponent);
        mockedTypedService = TestBed.inject(StockReportService);
        component = fixture.componentInstance;
        fixture.detectChanges();
    });

    it('should create', () => {
        expect(component).toBeTruthy();
    });

    it('should expect the same items', () => {
        let stockReportCriteria = new StockReportCriteria();
        stockReportCriteria.ownerId = "ES";
        stockReportCriteria.page = 1;
        stockReportCriteria.pageSize = 10;

        mockedTypedService!.criteriaChanged(stockReportCriteria);

        expect(component.stockReport).toBe(stockReport);
    });

    it('should reset stockReport if ownerId is empty or ALL', () => {
        component.stockReport = [{ Id: 'test' }] as any;
        component.onNewCriteria({ ownerId: 'ALL' });
        expect(component.stockReport.length).toBe(0);
    });

    it('should call onPerformSearch if ownerId is valid', () => {
        const spy = spyOn(component, 'onPerformSearch');
        component.onNewCriteria({ ownerId: 'ES' });
        expect(spy).toHaveBeenCalledWith(component.pageIndex, component.pageSize);
    });


    it('should call onPerformSearch with updated pagination', () => {
        const spy = spyOn(component, 'onPerformSearch');
        const event = { pageIndex: 2, pageSize: 50 } as PageEvent;

        component.onPaginateChange(event);

        expect(spy).toHaveBeenCalledWith(3, 50); // porque suma 1 al pageIndex
    });

    it('should call criteriaChanged with correct criteria', () => {
        const spy = spyOn(mockedTypedService, 'criteriaChanged');
        component.ownerId = 'ES';
        component.onPerformSearch(1, 10);

        expect(spy).toHaveBeenCalledWith(jasmine.objectContaining({
            ownerId: 'ES',
            page: 1,
            pageSize: 10
        }));
    });

    it('should show alert if stockReport is empty', () => {
        component.stockReport = [];
        const alertSpy = spyOn(window, 'alert');
        component.onDownloadReport();
        expect(alertSpy).toHaveBeenCalledWith('Select an owner to export the data');
    });

    it('should call reportRequested if stockReport has data', () => {
        component.ownerId = 'ES';
        component.stockReport = [{ Id: '1' }] as any;
        const spy = spyOn(mockedTypedService, 'reportRequested');
        component.onDownloadReport();
        expect(spy).toHaveBeenCalledWith('ES');
    });

});

Y me dice esto:

[StockReportComponent](http://localhost:9876/context.html?spec=StockReportComponent) > [should call criteriaChanged with correct criteria](http://localhost:9876/context.html?spec=StockReportComponent%20should%20call%20criteriaChanged%20with%20correct%20criteria)
Error: <spyOn> : criteriaChanged has already been spied upon
Usage: spyOn(<object>, <methodName>)
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/reports/stock/stockReport.component.spec.ts:132:21)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
[StockReportComponent](http://localhost:9876/context.html?spec=StockReportComponent) > [should call reportRequested if stockReport has data](http://localhost:9876/context.html?spec=StockReportComponent%20should%20call%20reportRequested%20if%20stockReport%20has%20data)
Error: <spyOn> : reportRequested has already been spied upon
Usage: spyOn(<object>, <methodName>)
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/reports/stock/stockReport.component.spec.ts:153:21)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)