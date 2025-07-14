Ahora este:

import { Component, OnDestroy, OnInit } from "@angular/core";
import { DatePipe } from "@angular/common";
import { MatDialog } from "@angular/material/dialog";
import { ComponentBase } from "src/app/core/componentBase";
import { StockReportService } from "./stockReport.service";
import { StockReport, StockReportCriteria } from "./stockReport";
import { PageEvent } from "@angular/material/paginator";
import { Subscription } from "rxjs";
import { EntityTrackerError } from "src/app/core/entityTrackerError";
import saveAs from "file-saver";
import { OwnersService } from "src/app/shared/owners/owners.service"

@Component({
    templateUrl: './stockReport.component.html',
})

export class StockReportComponent extends ComponentBase implements OnInit, OnDestroy {

    constructor(
        dialog: MatDialog, private stockReportService: StockReportService, public datePipe: DatePipe, private ownersService:OwnersService) {
        super(dialog);
    }

    sub: Subscription | undefined;
    subReport: Subscription | undefined;

    ownerId: string | undefined;
    stockReport: StockReport[] = []

    pageIndex: number = 1;
    pageSize: number = 20;
    totalCount: number = 0;

    ngOnInit() {
        this.sub = this.ownersService.ownerChangeAction$.subscribe((data)=>
        {          
            if(this.ownerId!==data.ownerId)
            {
                this.ownerId = data.ownerId;
            }
            this.onPerformSearch(this.pageIndex,this.pageSize); 
        }); 
        this.sub = this.stockReportService.stockReportSearch$.subscribe(
            {
                next: (pagedResultStockReport) => {
                    this.stockReport = pagedResultStockReport.results;
                    this.totalCount = pagedResultStockReport.paginatedInfo?.totalCount??0;
                    this.pageSize = pagedResultStockReport.paginatedInfo?.pageSize??10;
                    this.pageIndex = (pagedResultStockReport.paginatedInfo?.offset??0) / (pagedResultStockReport.paginatedInfo?.pageSize??10);
                    if (this.pageIndex == 0)
                        this.pageIndex = 1;
                },
                error: (err) => {
                    var error = (<EntityTrackerError>err).friendlyMessage ?? 'Some error';
                    this.openDialog(error);
                    return;
                }
            }
        );

        this.subReport = this.stockReportService.report$.subscribe(
            {
                next: (data) => {
                    var date = Date.now();
                    const blob = new Blob([data], { type: 'text/csv' });
                    saveAs(blob, `${this.datePipe.transform(date, "yyyyMMdd")}_reportCampaigns_${this.ownerId}.csv`);
                },
                error: (error) => {
                    let errorMessage = error.friendlyMessage ?? 'Some error';
                    this.openDialog(errorMessage);
                }
            }
        )
    }

    onNewCriteria(data: any) {
        this.ownerId = data.ownerId ?? '';
        if(this.ownerId==='' || this.ownerId==='ALL')
        {
            this.stockReport = [];
        }
        else
        { 
            this.onPerformSearch(this.pageIndex, this.pageSize);
        }
    }

    onPaginateChange(event: PageEvent) {
        this.onPerformSearch(event.pageIndex + 1, event.pageSize);
    }

    onPerformSearch(page: number, pageSize: number) {
        let stockReportCriteria = new StockReportCriteria();
        stockReportCriteria.ownerId = this.ownerId;
        stockReportCriteria.page = page;
        stockReportCriteria.pageSize = pageSize;
        this.stockReportService.criteriaChanged(stockReportCriteria);
    }

    onDownloadReport(): void {

        if (!this.stockReport || this.stockReport.length == 0) {
            alert("Select an owner to export the data");
        }
        else {
            this.stockReportService.reportRequested(this.ownerId!);
        }
    }

    ngOnDestroy() {
        if (this.sub)
            this.sub.unsubscribe();
        if (this.subReport)
            this.subReport.unsubscribe();
    }
}

Esto es lo que tengo:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { MatDialogModule } from '@angular/material/dialog';
import { RouterTestingModule } from '@angular/router/testing';
import { of } from 'rxjs';
import { MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG, MsalService } from '@azure/msal-angular';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { DatePipe } from '@angular/common';
import { MatPaginatorModule } from '@angular/material/paginator';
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

describe('StockReportComponent', () => {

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
    let mockService;

    beforeEach(async () => {

        mockService = jasmine.createSpyObj(['criteriaChanged']);
        mockService.stockReportSearch$ = of(paginatedStockReport);
        mockService.report$ = of("");


        await TestBed.configureTestingModule({
    declarations: [StockReportComponent],
    imports: [MatDialogModule, FormsModule, ReactiveFormsModule, RouterTestingModule, MatPaginatorModule, BrowserAnimationsModule,
        SharedModule, ReactiveFormsModule, MatTableModule, MatPaginatorModule, MatDatepickerModule, MatSelectModule, MatNativeDateModule, MatIconModule,
        MatSortModule, MatTabsModule, MatInputModule, MatAutocompleteModule, MatExpansionModule, MatFormFieldModule, MatDialogModule, MatCheckboxModule],
    providers: [
        {
            provide: StockReportService, useValue: mockService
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
});