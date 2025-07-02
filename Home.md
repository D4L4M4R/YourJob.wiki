import { ComponentFixture, fakeAsync, flush, TestBed, tick } from '@angular/core/testing';

import { PricingListComponent } from './pricing-list.component';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of, Subject } from 'rxjs';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { EditingPricingData, FormStatusByType } from 'src/app/campaign-modification/campaign-detail';
import { PricingType } from 'src/app/enums/pricingType';
import { MatDialog } from '@angular/material/dialog';
import { PricingService } from '../../pricing-modification.service';

fdescribe('PricingListComponent', () => {
  let component: PricingListComponent;
  let fixture: ComponentFixture<PricingListComponent>;

  let editingSubject: Subject<EditingPricingData>;
  let statusSubject: Subject<FormStatusByType>;

  const mockDialog = {
    open: jasmine.createSpy('open').and.returnValue({
      afterClosed: () => of(true)
    })
  };

  beforeEach(() => {
    editingSubject = new Subject<EditingPricingData>();
    statusSubject = new Subject<FormStatusByType>();

    const mockPricingService = {
      editingPricingIdAction$: editingSubject.asObservable(),
      formStatusAction$: statusSubject.asObservable()
    };

    TestBed.configureTestingModule({
      declarations: [PricingListComponent],
      providers: [
        DatePipe,
        { provide: MatDialog, useValue: mockDialog },
        { provide: PricingService, useValue: mockPricingService },
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
              parent: {
                parent: {
                  data: of({ resolvedData: { campaignDetail: {}, error: null } })
                }
              }
            }
          }
        },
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
        provideHttpClientTesting(),
      ]
    });
    fixture = TestBed.createComponent(PricingListComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should update current_index and status from service observables', fakeAsync(() => {
    component.ngOnInit();

    editingSubject.next({ type: PricingType.sale, index: 1, data: { pricingId: '123' } });
    statusSubject.next({ type: PricingType.sale, formStatus: FormStatus.Edit });

    //flush();
    tick();

    expect(component.current_index).toBe(1);
    expect(component.status).toBe(FormStatus.Edit);
  }));
});








import { MatDialog } from '@angular/material/dialog';
import { of } from 'rxjs';
import { PricingType } from 'src/app/enums/pricingType';
import { PricingService } from '../../pricing-modification.service';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { EditingPricingData, FormStatusByType } from '../../../campaign-detail';

describe('PricingListComponent', () => {
  let component: PricingListComponent;
  let fixture: ComponentFixture<PricingListComponent>;

  const mockDialog = {
    open: jasmine.createSpy('open').and.returnValue({
      afterClosed: () => of(true)
    })
  };

  const editingSubject = of<EditingPricingData>({ type: PricingType.lease, index: 1 });
  const statusSubject = of<FormStatusByType>({ type: PricingType.lease, formStatus: FormStatus.Edit });

  const mockPricingService = {
    editingPricingIdAction$: editingSubject,
    formStatusAction$: statusSubject
  };

  beforeEach(() => {
    TestBed.configureTestingModule({
      declarations: [PricingListComponent],
      providers: [
        { provide: MatDialog, useValue: mockDialog },
        { provide: PricingService, useValue: mockPricingService }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(PricingListComponent);
    component = fixture.componentInstance;

    component.pricingType = PricingType.lease;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });







  it('should emit onEditItem if editItem is called and confirm accepted', () => {
    component.status = FormStatus.Edit;
    component.current_index = 0; // distinto del index a editar
    spyOn(component.onEditItem, 'emit');

    component.editItem(1);
    expect(mockDialog.open).toHaveBeenCalled();
    expect(component.onEditItem.emit).toHaveBeenCalledWith(1);
  });

  it('should emit onDeleteItem if deleteItem is confirmed', () => {
    spyOn(component.onDeleteItem, 'emit');

    component.deleteItem(2);
    expect(mockDialog.open).toHaveBeenCalled();
    expect(component.onDeleteItem.emit).toHaveBeenCalledWith(2);
  });


  it('should return pricings as SalePriceDetail[]', () => {
    component.pricings = [{ pricingId: '1' }] as any;
    expect(component.castedSalePricings[0].pricingId).toBe('1');
  });

  it('should return pricings as PricingDetail[]', () => {
    component.pricings = [{ pricingId: '2' }] as any;
    expect(component.castedLeaseLoanPricings[0].pricingId).toBe('2');
  });
