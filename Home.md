He dejado los tests así:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { FormControl, FormGroup, FormsModule, ReactiveFormsModule } from '@angular/forms';
import { MatDialog, MatDialogModule } from '@angular/material/dialog';
import { RouterTestingModule } from '@angular/router/testing';
import { of, throwError } from 'rxjs';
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
import { HttpResponse, provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';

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
  let dialog: MatDialog;

  beforeEach(async () => {

    mockService = jasmine.createSpyObj(['searchCriteriaChanged']);
    mockService.search$ = of(pagedResultLogErrorModel);
    dialog = TestBed.inject(MatDialog);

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

  describe('LogErrorsComponent actions: paginate & delete flows', () => {

    it('onPaginateChange should call onPerformSearch with (pageIndex+1, pageSize)', () => {
      const spySearch = spyOn(component, 'onPerformSearch').and.callThrough();

      const ev = { pageIndex: 0, pageSize: 25 } as any; // PageEvent-like
      component.onPaginateChange(ev);

      expect(spySearch).toHaveBeenCalledWith(1, 25);
    });

    it('onDelete should open confirm dialog with expected text', () => {
      const spyOpenConfirm = spyOn(component, 'openConfirmDialogToDelete').and.callThrough();
      component.onDelete();
      expect(spyOpenConfirm).toHaveBeenCalledWith('Are you sure to delete?');
    });

    it('openConfirmDialogToDelete: success path (all 204) -> shows success and clears selection + triggers search', () => {
      // Arrange dialog closes with "true"
      spyOn(dialog, 'open').and.returnValue({ afterClosed: () => of(true) } as any);
      // Mock deleteLog: all 204
      (mockedTypedService as any).deleteLog = jasmine.createSpy('deleteLog').and.callFake((id: string) =>
        of(new HttpResponse<any>({ status: 204 }))
      );

      // Prepare selection with two ids
      const rows = [{ id: 'log1' } as any, { id: 'log2' } as any];
      rows.forEach(r => component.selection.select(r));

      const spyOpenDialog = spyOn<any>(component, 'openDialog').and.stub();
      const spySearch = spyOn(component, 'onPerformSearch').and.stub();

      // Act
      component.openConfirmDialogToDelete('Sure?');

      // Assert
      expect((mockedTypedService as any).deleteLog).toHaveBeenCalledTimes(2);
      expect(spyOpenDialog).toHaveBeenCalledWith('All delete operations have been completed successfully');
      expect(component.selection.selected.length).toBe(0);
      expect(spySearch).toHaveBeenCalled();
    });

    it('openConfirmDialogToDelete: partial failures (one non-204) -> shows failures count', () => {
      spyOn(dialog, 'open').and.returnValue({ afterClosed: () => of(true) } as any);

      // First 204, second 500
      (mockedTypedService as any).deleteLog = jasmine.createSpy('deleteLog').and.returnValues(
        of(new HttpResponse<any>({ status: 204 })),
        of(new HttpResponse<any>({ status: 500 }))
      );

      component.selection.select({ id: 'a' } as any);
      component.selection.select({ id: 'b' } as any);

      const spyOpenDialog = spyOn<any>(component, 'openDialog').and.stub();

      component.openConfirmDialogToDelete('Sure?');

      expect((mockedTypedService as any).deleteLog).toHaveBeenCalledTimes(2);
      expect(spyOpenDialog).toHaveBeenCalledWith('1 delete operations have failed');
    });

    it('openConfirmDialogToDelete: API error -> shows error message', () => {
      spyOn(dialog, 'open').and.returnValue({ afterClosed: () => of(true) } as any);

      (mockedTypedService as any).deleteLog = jasmine.createSpy('deleteLog').and.returnValue(
        // Simulate service error with .message (component uses err.message ?? 'Some error')
        // Could also include friendlyMessage if you adapt the component accordingly.
        // eslint-disable-next-line rxjs/no-ignored-error
        throwError(() => ({ message: 'Oops' }))
      );

      component.selection.select({ id: 'x' } as any);

      const spyOpenDialog = spyOn<any>(component, 'openDialog').and.stub();

      component.openConfirmDialogToDelete('Sure?');

      expect((mockedTypedService as any).deleteLog).toHaveBeenCalledTimes(1);
      expect(spyOpenDialog).toHaveBeenCalledWith('Oops');
    });
  });

});


Pero algo he roto porque tengo estos errores:

[LogErrorsComponent](http://localhost:9876/context.html?spec=LogErrorsComponent) > [should create](http://localhost:9876/context.html?spec=LogErrorsComponent%20should%20create)
Error: Cannot configure the test module when the test module has already been instantiated. Make sure you are not using `inject` before `TestBed.configureTestingModule`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1944:14)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1789:37)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/src/app/logs/logErrors/log-errors.component.spec.ts:134:19)
    at Generator.next (<anonymous>)
    at asyncGeneratorStep (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:3:1)
    at _next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:17:1)
    at executor (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:22:1)
    at new ZoneAwarePromise (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:2702:25)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:14:1)
[LogErrorsComponent](http://localhost:9876/context.html?spec=LogErrorsComponent) > [should draw the logs once the service is called](http://localhost:9876/context.html?spec=LogErrorsComponent%20should%20draw%20the%20logs%20once%20the%20service%20is%20called)
Error: Cannot configure the test module when the test module has already been instantiated. Make sure you are not using `inject` before `TestBed.configureTestingModule`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1944:14)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1789:37)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/src/app/logs/logErrors/log-errors.component.spec.ts:134:19)
    at Generator.next (<anonymous>)
    at asyncGeneratorStep (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:3:1)
    at _next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:17:1)
    at executor (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:22:1)
    at new ZoneAwarePromise (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:2702:25)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:14:1)
[LogErrorsComponent](http://localhost:9876/context.html?spec=LogErrorsComponent) > [LogErrorsComponent actions: paginate & delete flows](http://localhost:9876/context.html?spec=LogErrorsComponent%20LogErrorsComponent%20actions%3A%20paginate%20%26%20delete%20flows) > [openConfirmDialogToDelete: success path (all 204) -> shows success and clears selection + triggers search](http://localhost:9876/context.html?spec=LogErrorsComponent%20LogErrorsComponent%20actions%3A%20paginate%20%26%20delete%20flows%20openConfirmDialogToDelete%3A%20success%20path%20(all%20204)%20-%3E%20shows%20success%20and%20clears%20selection%20%2B%20triggers%20search)
Error: Cannot configure the test module when the test module has already been instantiated. Make sure you are not using `inject` before `TestBed.configureTestingModule`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1944:14)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1789:37)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/src/app/logs/logErrors/log-errors.component.spec.ts:134:19)
    at Generator.next (<anonymous>)
    at asyncGeneratorStep (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:3:1)
    at _next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:17:1)
    at executor (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:22:1)
    at new ZoneAwarePromise (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:2702:25)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:14:1)
[LogErrorsComponent](http://localhost:9876/context.html?spec=LogErrorsComponent) > [LogErrorsComponent actions: paginate & delete flows](http://localhost:9876/context.html?spec=LogErrorsComponent%20LogErrorsComponent%20actions%3A%20paginate%20%26%20delete%20flows) > [openConfirmDialogToDelete: partial failures (one non-204) -> shows failures count](http://localhost:9876/context.html?spec=LogErrorsComponent%20LogErrorsComponent%20actions%3A%20paginate%20%26%20delete%20flows%20openConfirmDialogToDelete%3A%20partial%20failures%20(one%20non-204)%20-%3E%20shows%20failures%20count)
Error: Cannot configure the test module when the test module has already been instantiated. Make sure you are not using `inject` before `TestBed.configureTestingModule`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1944:14)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1789:37)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/src/app/logs/logErrors/log-errors.component.spec.ts:134:19)
    at Generator.next (<anonymous>)
    at asyncGeneratorStep (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:3:1)
    at _next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:17:1)
    at executor (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:22:1)
    at new ZoneAwarePromise (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:2702:25)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:14:1)
[LogErrorsComponent](http://localhost:9876/context.html?spec=LogErrorsComponent) > [LogErrorsComponent actions: paginate & delete flows](http://localhost:9876/context.html?spec=LogErrorsComponent%20LogErrorsComponent%20actions%3A%20paginate%20%26%20delete%20flows) > [onPaginateChange should call onPerformSearch with (pageIndex+1, pageSize)](http://localhost:9876/context.html?spec=LogErrorsComponent%20LogErrorsComponent%20actions%3A%20paginate%20%26%20delete%20flows%20onPaginateChange%20should%20call%20onPerformSearch%20with%20(pageIndex%2B1%2C%20pageSize))
Error: Cannot configure the test module when the test module has already been instantiated. Make sure you are not using `inject` before `TestBed.configureTestingModule`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1944:14)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1789:37)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/src/app/logs/logErrors/log-errors.component.spec.ts:134:19)
    at Generator.next (<anonymous>)
    at asyncGeneratorStep (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:3:1)
    at _next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:17:1)
    at executor (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:22:1)
    at new ZoneAwarePromise (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:2702:25)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:14:1)
[LogErrorsComponent](http://localhost:9876/context.html?spec=LogErrorsComponent) > [LogErrorsComponent actions: paginate & delete flows](http://localhost:9876/context.html?spec=LogErrorsComponent%20LogErrorsComponent%20actions%3A%20paginate%20%26%20delete%20flows) > [onDelete should open confirm dialog with expected text](http://localhost:9876/context.html?spec=LogErrorsComponent%20LogErrorsComponent%20actions%3A%20paginate%20%26%20delete%20flows%20onDelete%20should%20open%20confirm%20dialog%20with%20expected%20text)
Error: Cannot configure the test module when the test module has already been instantiated. Make sure you are not using `inject` before `TestBed.configureTestingModule`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1944:14)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1789:37)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/src/app/logs/logErrors/log-errors.component.spec.ts:134:19)
    at Generator.next (<anonymous>)
    at asyncGeneratorStep (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:3:1)
    at _next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:17:1)
    at executor (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:22:1)
    at new ZoneAwarePromise (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:2702:25)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:14:1)
[LogErrorsComponent](http://localhost:9876/context.html?spec=LogErrorsComponent) > [LogErrorsComponent actions: paginate & delete flows](http://localhost:9876/context.html?spec=LogErrorsComponent%20LogErrorsComponent%20actions%3A%20paginate%20%26%20delete%20flows) > [openConfirmDialogToDelete: API error -> shows error message](http://localhost:9876/context.html?spec=LogErrorsComponent%20LogErrorsComponent%20actions%3A%20paginate%20%26%20delete%20flows%20openConfirmDialogToDelete%3A%20API%20error%20-%3E%20shows%20error%20message)
Error: Cannot configure the test module when the test module has already been instantiated. Make sure you are not using `inject` before `TestBed.configureTestingModule`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1944:14)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1789:37)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/src/app/logs/logErrors/log-errors.component.spec.ts:134:19)
    at Generator.next (<anonymous>)
    at asyncGeneratorStep (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:3:1)
    at _next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:17:1)
    at executor (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:22:1)
    at new ZoneAwarePromise (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:2702:25)
    at UserContext.<anonymous> (http://localhos