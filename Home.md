Tengo este componente:

import { DatePipe } from "@angular/common";
import { Component, OnDestroy, OnInit } from "@angular/core";
import { FormBuilder, FormControl, FormGroup } from "@angular/forms";
import { PageEvent } from "@angular/material/paginator";
import { MatTableDataSource } from "@angular/material/table";
import { ActivatedRoute, Router } from "@angular/router";
import { forkJoin, Observable, Subscription } from "rxjs";
import { Environments } from "src/app/enums/enumEnvironments";
import { LogErrorStatus } from "src/app/enums/enumLogErrorStatusFilter";
import { LogErrorModel } from "./log-errors";
import { LogErrorsService } from "./log-errors.service";
import { SelectionModel } from '@angular/cdk/collections';
import { PolicyTypes } from "src/app/core/common";
import { AuthService } from "src/app/core/auth.service";
import { ConfirmDialogComponent } from "src/app/shared/confirm-dialog/confirm-dialog.component";
import { MatDialog } from "@angular/material/dialog";
import { ComponentBase } from "src/app/core/componentBase";
import { HttpResponse } from "@angular/common/http";
import { EntityTrackerError } from "src/app/core/entityTrackerError";

@Component({
    templateUrl: './log-errors.component.html'
})

export class LogErrorsComponent extends ComponentBase implements OnInit, OnDestroy {

    isCampaignLog: boolean = false;

    logErrorModelList: LogErrorModel[] = [];

    displayedColumns: string[] = ['select', 'id', 'entityId', 'date', 'actionType', 'description', 'receivedJSON',
        'exceptionMessage', 'status', 'dateSolved', 'lastUpdateDate', 'stackTrace', 'buttons'];
    dataSource = new MatTableDataSource<LogErrorModel>(this.logErrorModelList);
    selection = new SelectionModel<LogErrorModel>(true, []);

    sub: Subscription | undefined;
    sub2: Subscription | undefined;
    sub3: Subscription | undefined;
    dialogSub: Subscription | undefined;
    deleteSub: Subscription | undefined;

    enumLogErrorStatusFilter = Object.values(LogErrorStatus).filter((f) => isNaN(Number(f)));
    enumEnvironments = Object.values(Environments).filter((f) => isNaN(Number(f)));
    policyTypesEnum = PolicyTypes;

    logErrorsSearchForm!: FormGroup;
    dateRange = new FormGroup({
        start: new FormControl(),
        end: new FormControl()
    });

    constructor(private formBuilder: FormBuilder,
        public datePipe: DatePipe,
        dialog: MatDialog,
        private router: Router,
        private route: ActivatedRoute,
        private logErrorsService: LogErrorsService,
        private authService: AuthService) {
        super(dialog);

    }

    ngOnInit() {
        this.logErrorsSearchForm = this.formBuilder.group(
            {
                id: '',
                logErrorStatus: 'Open',
                environment: '',
                pageSize: '10',
                pageIndex: '1',
                totalCount: ''
            }
        );

        this.GetParams();

        this.sub2 = this.route.queryParamMap.subscribe((params) => {
            console.log(params);

        });

        this.sub = this.logErrorsService.search$.subscribe(
            {
                next: (pagedResultLogErrors) => {
                    this.logErrorModelList = pagedResultLogErrors.results;
                    if(this.logErrorModelList && this.logErrorModelList.length>0)
                    {
                        this.logErrorModelList.forEach((element, index) => {
                            element.position = index + 1;
                        });
                    }
                    this.dataSource = new MatTableDataSource<LogErrorModel>(this.logErrorModelList);
                    this.logErrorsSearchForm.value['totalCount'] = pagedResultLogErrors.header.totalCount;
                    this.logErrorsSearchForm.value['pageSize'] = pagedResultLogErrors.header.pageSize;
                    this.logErrorsSearchForm.value['pageIndex'] = pagedResultLogErrors.header.offset / pagedResultLogErrors.header.pageSize;

                    this.logErrorsSearchForm.markAsPristine();
                },
                error: (err) => {
                    var error = (<EntityTrackerError>err).friendlyMessage ?? 'Some error';
                    this.openDialog(error);
                    return;
                }
            }
        );

        this.onPerformSearch()
    }

    private GetParams() {
        let id: string = this.route.snapshot.queryParams['id'];
        if (id == undefined)
            id = '';

        let logErrorStatus: string = this.route.snapshot.queryParams['logErrorStatus'];
        if (logErrorStatus == undefined)
            logErrorStatus = "Open"

        let environment: string = this.route.snapshot.queryParams['environment'];
        if (environment == undefined)
            environment = '';

        let startDateFrom: string = this.route.snapshot.queryParams['startDateFrom'];
        if (startDateFrom == undefined)
            startDateFrom = '';

        let startDateTo: string = this.route.snapshot.queryParams['startDateTo'];
        if (startDateTo == undefined)
            startDateTo = '';

        this.logErrorsSearchForm.reset({
            id: id,
            logErrorStatus: logErrorStatus,
            environment: environment,
        });
        this.dateRange.reset({
            start: startDateFrom,
            end: startDateTo
        });
    }

    onPerformSearch(pageIndex: number = 1, pageSize: number = 10) {
        if (this.logErrorsSearchForm.valid) {

            this.logErrorsSearchForm.value['pageIndex'] = pageIndex;
            this.logErrorsSearchForm.value['pageSize'] = pageSize;

            this.logErrorsSearchForm.value['startDateFrom'] = this.datePipe.transform(this.dateRange.value['start'], 'dd/MM/yyyy');
            this.logErrorsSearchForm.value['startDateTo'] = this.datePipe.transform(this.dateRange.value['end'], 'dd/MM/yyyy');

            this.logErrorsSearchForm.markAsPristine();
            this.logErrorsService.searchCriteriaChanged(this.logErrorsSearchForm);
        }
    }

    onPaginateChange(event: PageEvent) {
        this.onPerformSearch(event.pageIndex + 1, event.pageSize);
    }

    authorize(policy: PolicyTypes): boolean {
        return this.authService.authorize(policy);
    }

    onDelete() {
        this.openConfirmDialogToDelete(`Are you sure to delete?`);

    }

    openConfirmDialogToDelete(text: string) {
        const dialogRef = this.dialog.open(ConfirmDialogComponent, {
            width: '250px',
            data: { title: 'Confirm', message: text }
          });

        this.dialogSub = dialogRef.afterClosed().subscribe(result => {
            if (result === true) {
                var requestArray: Observable<HttpResponse<any>>[] = [];
                this.selection.selected.forEach(e => {
                    if (e.id) {
                        requestArray.push(this.logErrorsService.deleteLog(e.id));
                    }
                });
                this.sub3 = forkJoin(requestArray).subscribe({
                    next: (results) => {
                        let failedResults = 0;
                        results.forEach(x => {
                            var a = x.status;
                            if (x.status != 204) {
                                failedResults++;
                            }
                        });
                        if (failedResults > 0) {
                            this.openDialog(failedResults + " delete operations have failed");
                        } else {
                            this.openDialog("All delete operations have been completed successfully");
                        }

                        this.selection.clear();
                        this.onPerformSearch();
                    },
                    error: (err) => {
                        var error = (<EntityTrackerError>err).message ?? 'Some error';
                        this.openDialog(error);
                        return;
                    }
                });
            }
        });
    }

    GoToEdit(logErrorModel: LogErrorModel) {
        this.router.navigate(['/logErrors', logErrorModel.id, 'edit'],
            {
                queryParams: {
                    id: this.logErrorsSearchForm.value['id'],
                    logErrorStatus: this.logErrorsSearchForm.value['logErrorStatus'],
                    environment: this.logErrorsSearchForm.value['environment'],
                    startDateFrom: this.dateRange.value['start'],
                    startDateTo: this.dateRange.value['end']
                }
            });
    }

    GoToDetail(logErrorModel: LogErrorModel) {
        this.router.navigate(['/logErrors', logErrorModel.id],
            {
                queryParams: {
                    id: this.logErrorsSearchForm.value['id'],
                    logErrorStatus: this.logErrorsSearchForm.value['logErrorStatus'],
                    environment: this.logErrorsSearchForm.value['environment'],
                    startDateFrom: this.dateRange.value['start'],
                    startDateTo: this.dateRange.value['end']
                }
            });
    }

    isAllSelected() {
        const numSelected = this.selection.selected.length;
        const numRows = this.dataSource.data.length;
        return numSelected === numRows;
    }

    /** Selects all rows if they are not all selected; otherwise clear selection. */
    masterToggle() {
        if(this.isAllSelected())
        {
            this.selection.clear();
        }
        else
        {
            if(this.dataSource.data)
            {
                this.dataSource.data.forEach(row => this.selection.select(row));
            }
        }
    }

    /** The label for the checkbox on the passed row */
    checkboxLabel(row?: LogErrorModel): string {
        if (!row) {
            return `${this.isAllSelected() ? 'select' : 'deselect'} all`;
        }
        return `${this.selection.isSelected(row) ? 'deselect' : 'select'} row ${row.position! + 1}`;
    }

    clearDateRange($event: Event) {
        $event.stopPropagation();
        this.dateRange = new FormGroup({
            start: new FormControl(),
            end: new FormControl()
        });
    }

    ngOnDestroy(): void {
        if (this.sub)
            this.sub.unsubscribe();
        if (this.sub2)
            this.sub2.unsubscribe();
        if (this.sub3)
            this.sub3.unsubscribe();
        if (this.dialogSub)
            this.dialogSub.unsubscribe();
        if (this.deleteSub)
            this.deleteSub.unsubscribe();
    }
}

Con estos tests:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { FormControl, FormGroup, FormsModule, ReactiveFormsModule } from '@angular/forms';
import { MatDialogModule } from '@angular/material/dialog';
import { RouterTestingModule } from '@angular/router/testing';
import { of } from 'rxjs';
import { MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG, MsalService } from '@azure/msal-angular';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { By } from '@angular/platform-browser';
import { LogErrorModel, UserAssignedModel } from './log-errors';
import { LogErrorStatus } from 'src/app/enums/enumLogErrorStatusFilter';
import { LogErrorsComponent } from './log-errors.component';
import { LogErrorsService } from './log-errors.service';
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
import { PagedResult } from 'src/app/core/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';

describe('LogErrorsComponent', () => {

  let userAssignedModel1: UserAssignedModel[] = [
    {
      dateAssigned: "",
      id: "id1a",
      dateUnassigned: "",
      logErrorId: "logErrorId1a",
      userName: "userName1a"
    },
    {
      dateAssigned: "",
      id: "id1b",
      dateUnassigned: "",
      logErrorId: "logErrorId1b",
      userName: "userName1b"
    }];

  let userAssignedModel2: UserAssignedModel[] = [
    {
      dateAssigned: "",
      id: "id2a",
      dateUnassigned: "",
      logErrorId: "logErrorId2a",
      userName: "userName2a"
    },
    {
      dateAssigned: "",
      id: "id2b",
      dateUnassigned: "",
      logErrorId: "logErrorId2b",
      userName: "userName2b"
    }];

  let logErrorModelList: LogErrorModel[] = [
    {
      position: 1,
      id: "id1",
      entityType: "entityType1",
      entiytId: "entiytId1",
      date: "",
      lastUpdateDate: "",
      actionType: 1,
      description: "description1",
      receivedJSON: "receivedJSON1",
      exceptionMessage: "exceptionMessage1",
      userAssigned: userAssignedModel1,
      dateSolved: "",
      severity: "severity1",
      stackTrace: "stackTrace1",
      countryDelegationId: "countryDelegationId1",
      comments: "comments1",
      status: LogErrorStatus.Open,
      userAssignedName: "userAssignedName1"
    },
    {
      position: 2,
      id: "id2",
      entityType: "entityType2",
      entiytId: "entiytId2",
      date: "",
      lastUpdateDate: "",
      actionType: 1,
      description: "description2",
      receivedJSON: "receivedJSON2",
      exceptionMessage: "exceptionMessage2",
      userAssigned: userAssignedModel2,
      dateSolved: "",
      severity: "severity2",
      stackTrace: "stackTrace2",
      countryDelegationId: "countryDelegationId2",
      comments: "comments2",
      status: LogErrorStatus.Open,
      userAssignedName: "userAssignedName2"
    }
  ];

  let pagedResultLogErrorModel: PagedResult<LogErrorModel> = {
    results: logErrorModelList,
    currentPage: 0,
    firstRowOnPage: 0,
    header: "",
    lastRowOnPage: 0,
    linkTemplate: "",
    pageCount: 1,
    pageSize: 1,
    rowCount: 1
  };

  let component: LogErrorsComponent;
  let fixture: ComponentFixture<LogErrorsComponent>;
  let mockedTypedService: LogErrorsService;
  let mockService;

  beforeEach(async () => {

    mockService = jasmine.createSpyObj(['searchCriteriaChanged']);
    mockService.search$ = of(pagedResultLogErrorModel);

    await TestBed.configureTestingModule({
    declarations: [LogErrorsComponent],
    imports: [MatDialogModule, FormsModule, ReactiveFormsModule, RouterTestingModule, MatPaginatorModule, BrowserAnimationsModule,
        SharedModule, ReactiveFormsModule, MatTableModule, MatPaginatorModule, MatDatepickerModule, MatSelectModule, MatNativeDateModule, MatIconModule,
        MatSortModule, MatTabsModule, MatInputModule, MatAutocompleteModule, MatExpansionModule, MatFormFieldModule, MatDialogModule, MatCheckboxModule],
    providers: [
        {
            provide: LogErrorsService, useValue: mockService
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

    fixture = TestBed.createComponent(LogErrorsComponent);
    mockedTypedService = TestBed.inject(LogErrorsService);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should draw the logs once the service is called', () => {
    let fg: FormGroup = new FormGroup({
      id: new FormControl(''),
      logErrorStatus: new FormControl(logErrorModelList[0].status),
      environment: new FormControl(''),
      pageSize: new FormControl('10'),
      pageIndex: new FormControl('1'),
      totalCount: new FormControl('')
    });

    mockedTypedService!.searchCriteriaChanged(fg);

    expect(component.logErrorModelList?.length).toBe(logErrorModelList.length);

    let table = fixture.debugElement.query(By.css('.table'));

    if (table) {
      const tableHtml = table.nativeElement;
      //Header + array length
      expect(tableHtml.rows.length).toBe(1 + logErrorModelList.length);
    }
    else
      expect(table).toBeDefined();
  });
});

Me puedes hacer tests para los metodos onPaginateChange, onDelete y openConfirmDialogToDelete?