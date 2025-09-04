import { ComponentFixture, TestBed } from '@angular/core/testing';

import { PricingEditComponent } from './pricing-edit.component';
import { PricingDetail } from 'src/app/campaign-modification/campaign-detail';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ReactiveFormsModule, FormBuilder, FormControl, FormGroup, Validators, FormArray } from '@angular/forms';
import { PricingService } from '../../pricing-modification.service';
import { MatDialog, MatDialogModule } from '@angular/material/dialog';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { PricingType } from 'src/app/enums/pricingType';
import { of, Subject } from 'rxjs';
import { EditingPricingData, FormStatusByType } from 'src/app/campaign-modification/campaign-detail';

// ---------- Fake service para controlar las emisiones ----------
class FakePricingService {
  editingPricingIdAction$ = new Subject<EditingPricingData>();
  formStatusAction$ = new Subject<FormStatusByType>();
}

describe('PricingEditComponent', () => {
  let component: PricingEditComponent;
  let fixture: ComponentFixture<PricingEditComponent>;
  let fb: FormBuilder;
  let md: MatDialog;
  let ps: FakePricingService;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [PricingEditComponent],
      imports: [ReactiveFormsModule, MatDialogModule],
      providers: [
        MatDialog,
        FormBuilder,
        { provide: PricingService, useClass: FakePricingService },
        provideHttpClient(withInterceptorsFromDi()),
        provideHttpClientTesting()
      ]
    }).compileComponents();
    fb = TestBed.inject(FormBuilder);
    md = TestBed.inject(MatDialog);
    ps = TestBed.inject(PricingService) as unknown as FakePricingService;
  });

  beforeEach(() => {
    fixture = TestBed.createComponent(PricingEditComponent);
    component = fixture.componentInstance;
    component.form = new FormGroup({
      monthFee: new FormControl(),
      vat: new FormControl(),
      downPayment: new FormControl(),
      termInMonths: new FormControl()
    });

    // Spy global único para todos los tests
    spyOn(md, 'open').and.returnValue({ afterClosed: () => of(true) } as any);

    fixture.detectChanges();
  })

  it('should return true for duplicate values', () => {
    const price: PricingDetail = {
      downPayment: 1000,
      yearKms: 15000,
      termInMonths: 36,
      annualMileageUnit: 'km',
      monthFee: undefined,
      monthFeeExcludingTaxes: undefined,
      debitInterest: undefined,
      effectiveInterest: undefined,
      totalAmountToBePaid: undefined,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: undefined
    };
    const result = component.compareItem(price, 1000, 15000, 36);
    expect(result).toBe(true);
  });

  it('should return false for downPayment', () => {
    const price: PricingDetail = {
      downPayment: 1001,
      yearKms: 15000,
      termInMonths: 36,
      annualMileageUnit: 'km',
      monthFee: undefined,
      monthFeeExcludingTaxes: undefined,
      debitInterest: undefined,
      effectiveInterest: undefined,
      totalAmountToBePaid: undefined,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: undefined
    };
    const result = component.compareItem(price, 1000, 15000, 36);
    expect(result).toBe(false);
  });

  it('should return false for yearKms', () => {
    const price: PricingDetail = {
      downPayment: 1000,
      yearKms: 15001,
      termInMonths: 36,
      annualMileageUnit: 'km',
      monthFee: undefined,
      monthFeeExcludingTaxes: undefined,
      debitInterest: undefined,
      effectiveInterest: undefined,
      totalAmountToBePaid: undefined,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: undefined
    };
    const result = component.compareItem(price, 1000, 15000, 36);
    expect(result).toBe(false);
  });

  it('should return false for termInMonths', () => {
    const price: PricingDetail = {
      downPayment: 1000,
      yearKms: 15000,
      termInMonths: 31,
      annualMileageUnit: 'km',
      monthFee: undefined,
      monthFeeExcludingTaxes: undefined,
      debitInterest: undefined,
      effectiveInterest: undefined,
      totalAmountToBePaid: undefined,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: undefined
    };
    const result = component.compareItem(price, 1000, 15000, 36);
    expect(result).toBe(false);
  });

  it('should return false for annualMileageUnit', () => {
    const price: PricingDetail = {
      downPayment: 1000,
      yearKms: 15000,
      termInMonths: 39,
      annualMileageUnit: 'miles',
      monthFee: undefined,
      monthFeeExcludingTaxes: undefined,
      debitInterest: undefined,
      effectiveInterest: undefined,
      totalAmountToBePaid: undefined,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: undefined
    };
    const result = component.compareItem(price, 1000, 15000, 36);
    expect(result).toBe(false);
  });

  it('should return false for undefined values', () => {
    const price: PricingDetail = {
      downPayment: undefined,
      yearKms: undefined,
      termInMonths: undefined,
      annualMileageUnit: undefined,
      monthFee: undefined,
      monthFeeExcludingTaxes: undefined,
      debitInterest: undefined,
      effectiveInterest: undefined,
      totalAmountToBePaid: undefined,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: undefined
    };
    const result = component.compareItem(price, 1000, 15000, 36);
    expect(result).toBe(false);
  });

  it('should return false for undefined parameters', () => {
    const price: PricingDetail = {
      downPayment: 1000,
      yearKms: 15000,
      termInMonths: 36,
      annualMileageUnit: 'miles',
      monthFee: undefined,
      monthFeeExcludingTaxes: undefined,
      debitInterest: undefined,
      effectiveInterest: undefined,
      totalAmountToBePaid: undefined,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: undefined
    };
    const result = component.compareItem(price, undefined, undefined, undefined);
    expect(result).toBe(false);
  });

  it('should compare loan items correctly', () => {
    const loanItem = { downPayment: 1000, termInMonths: 24 } as any;
    const result = component.compareLoanItem(loanItem, 1000, undefined, 24);
    expect(result).toBe(true);
  });

  it('should return month fee excluding taxes correctly', () => {
    const result = component['getMonthFeeExcludingTaxes'](121, 0.21);
    expect(result).toBeCloseTo(100, 1);
  });

  it('should return total amount to be paid', () => {
    const result = component['getTotalAmountToBePaid'](100, 12, 200);
    expect(result).toBe(1000);
  });

  it('should return 0 if result of total amount to be paid is negative', () => {
    const result = component['getTotalAmountToBePaid'](100, 2, 300);
    expect(result).toBe(0);
  });

  it('should update down payment validation', () => {
    component.form.get('monthFee')?.setValue(100);
    component.form.get('termInMonths')?.setValue(12);
    component['updateDownPaymentValidation']();
    const validators = component.form.get('downPayment')?.validator?.({} as any);
    expect(validators?.['max']).toBeUndefined();
    expect(component.validateMaxDownPaymentMessage).toBe('1200');
  });

  it('should mark all controls as touched', () => {
    const control = component.form.get('monthFee')!;
    spyOn(control, 'markAsTouched');
    component.markAllAsTouched();
    expect(control.markAsTouched).toHaveBeenCalledWith({ onlySelf: true });
  });

  it('should detect value in master data', () => {
    const result = component['valueIsInMasterData']('km', [{
      value: 'km', code: '1',
      field: undefined,
      tenant: undefined,
      id: undefined
    }]);
    expect(result).toBe(true);
  });

  it('should return false if value not in master data', () => {
    const result = component['valueIsInMasterData']('miles', [{
      value: 'km', code: '1',
      field: undefined,
      tenant: undefined,
      id: undefined
    }]);
    expect(result).toBe(false);
  });

  it('should reset the form when stopEditing is called', () => {
    const spy = spyOn(component.form, 'reset');
    component['stopEditing']();
    expect(spy).toHaveBeenCalled();
  });

  it('should call onSaveItem with pricingData if status is New', () => {
    component.status = FormStatus.New;
    const pricingData = { price: 100 } as any;
    spyOn(component.onSaveItem, 'next');
    component['saveItem'](pricingData);
    expect(component.onSaveItem.next).toHaveBeenCalledWith(pricingData);
  });

  it('should call onSaveItem with pricingData if status is Edit', () => {
    component.status = FormStatus.Edit;
    const pricingData = { price: 200 } as any;
    spyOn(component.onSaveItem, 'next');
    component['saveItem'](pricingData);
    expect(component.onSaveItem.next).toHaveBeenCalledWith(pricingData);
  });

  it('should detect duplicated sale ID', () => {
    const formArray = fb.array([
      fb.group({ pricingId: ['123'] }),
      fb.group({ pricingId: ['456'] }),
    ]);
    component.form = fb.group({ pricingId: ['123'] });
    component['currentIndex'] = 1;
    component.form.setParent(fb.group({ sale: formArray }));
    const result = component.checkDuplicateSaleId();
    expect(result).toBe(true);
  });

  it('should not detect duplicated sale ID when no match', () => {
    const formArray = fb.array([
      fb.group({ pricingId: ['123'] }),
      fb.group({ pricingId: ['456'] }),
    ]);
    component.form = fb.group({ pricingId: ['789'] });
    component['currentIndex'] = 1;
    component.form.setParent(fb.group({ sale: formArray }));
    const result = component.checkDuplicateSaleId();
    expect(result).toBe(false);
  });

  it('should emit onAddItem when no item is being edited', () => {
    spyOn(component.onAddItem, 'next');
    component.currentEditingItemId = '';
    component.onPricingAdding();
    expect(component.onAddItem.next).toHaveBeenCalledWith(null);
  });

  it('should emit onAddItem after confirmation when item is being edited', () => {
    spyOn(component.onAddItem, 'next');
    spyOn(component as any, 'openConfirmDialog').and.returnValue({ subscribe: (cb: any) => cb(true) } as any);
    component.currentEditingItemId = 'some-id';
    component.onPricingAdding();
    expect(component.onAddItem.next).toHaveBeenCalledWith(null);
  });

  it('should save valid sale pricing and stop editing', () => {
    const formValue = {
      vat: 0.21,
      monthFee: 10,
      downPayment: 0,
      termInMonths: 12
    };
    spyOn(component, 'checkDuplicateSalePricing').and.returnValue(false);
    spyOn(component, 'checkDuplicateSaleType').and.returnValue(false);
    spyOn(component, 'checkDuplicateSaleId').and.returnValue(false);
    spyOn(component as any, 'saveItem');
    spyOn(component as any, 'stopEditing');

    component.status = 0;
    component.pricingType = PricingType.sale;
    component.form.setValue(formValue);
    component.savePricing();

    expect(component.form?.valid).toBeTrue();
    expect((component as any).saveItem).toHaveBeenCalled();
    expect((component as any).stopEditing).toHaveBeenCalled();
  });

  it('should not save if form is invalid', () => {
    spyOn(component, 'markAllAsTouched');
    component.form = new FormGroup({ price: new FormControl(null, Validators.required) });
    component.savePricing();
    expect(component.markAllAsTouched).toHaveBeenCalled();
  });

  it('should return early if duplicate lease/loan pricing is detected', () => {
    const formValue = {
      vat: 0.21,
      monthFee: 100,
      downPayment: 0,
      termInMonths: 12
    };
    component.status = FormStatus.New;
    component.pricingType = PricingType.sale;

    spyOn(component, 'checkDuplicateSalePricing').and.returnValue(true);
    spyOn(component, 'checkDuplicateSaleType').and.returnValue(false);
    const saveSpy = spyOn(component as any, 'saveItem');
    const stopSpy = spyOn(component as any, 'stopEditing');

    component.form.setValue(formValue);
    component.savePricing();

    expect(component.form?.valid).toBeTrue();
    expect(saveSpy).not.toHaveBeenCalled();
    expect(stopSpy).not.toHaveBeenCalled();
  });

  it('should calculate monthFeeExcludingTaxes and save item for lease pricing', () => {
    const formValue = {
      vat: 0.21,
      monthFee: 121,
      downPayment: 0,
      termInMonths: 12
    };

    const expectedMonthFeeExcludingTaxes = 100;

    component.status = FormStatus.New;
    component.pricingType = PricingType.lease;

    spyOn(component, 'checkDuplicateLeaseLoanPricing').and.returnValue(false);
    spyOn(component, 'checkDuplicateLeaseLoanId').and.returnValue(false);
    const saveSpy = spyOn(component as any, 'saveItem');
    const stopSpy = spyOn(component as any, 'stopEditing');

    component.form = fb.group({
      vat: [formValue.vat],
      monthFee: [formValue.monthFee],
      downPayment: [formValue.downPayment],
      termInMonths: [formValue.termInMonths]
    });

    component.savePricing();

    expect(saveSpy).toHaveBeenCalled();
    const savedData = saveSpy.calls.mostRecent().args[0] as PricingDetail;
    expect(savedData.monthFeeExcludingTaxes).toBeCloseTo(expectedMonthFeeExcludingTaxes, 1);
    expect(stopSpy).toHaveBeenCalled();
  });

  it('should emit onCancelEdit if form is not dirty', () => {
    spyOn(component.onCancelEdit, 'next');
    spyOn(component as any, 'stopEditing');
    component.form.markAsPristine();
    component.cancel();
    expect(component.onCancelEdit.next).toHaveBeenCalled();
    expect((component as any).stopEditing).toHaveBeenCalled();
  });

  it('should emit onCancelEdit after confirm if form is dirty', () => {
    spyOn(component.onCancelEdit, 'next');
    spyOn(component as any, 'stopEditing');
    spyOn(component as any, 'openConfirmDialog').and.returnValue({ subscribe: (cb: any) => cb(true) } as any);
    component.form.markAsDirty();
    component.cancel();
    expect(component.onCancelEdit.next).toHaveBeenCalled();
    expect((component as any).stopEditing).toHaveBeenCalled();
  });

  it('should return current pricing from form', () => {
    const dummyArray = fb.array([fb.group({ pricingId: '1' })]);
    component.form = fb.group({}); // necesita tener parent
    component.form.setParent(fb.group({ lease: dummyArray }));
    const result = (component as any).currentPricings;
    expect(Array.isArray(result)).toBeTrue();
  });

  it('should return current loan pricing from form', () => {
    const dummyArray = fb.array([fb.group({ pricingId: '1' })]);
    component.form = fb.group({});
    component.form.setParent(fb.group({ loan: dummyArray }));
    const result = (component as any).currentLoanPricings;
    expect(Array.isArray(result)).toBeTrue();
  });

  it('should extract pricing details from FormArray', () => {
    const array = fb.array([
      fb.group({ pricingId: ['123'], monthFee: [100] }),
      fb.group({ pricingId: ['456'], monthFee: [200] })
    ]);
    const result = (component as any).extractPricingDetail(array);
    expect(result.length).toBe(2);
  });

  it('should extract loan pricing details from FormArray', () => {
    const array = fb.array([
      fb.group({ pricingId: ['aaa'], debitInterest: [3.5] }),
      fb.group({ pricingId: ['bbb'], debitInterest: [2.0] })
    ]);
    const result = (component as any).extractLoanPricingDetail(array);
    expect(result.length).toBe(2);
  });

  it('should detect duplicate lease or loan pricing', () => {
    component.pricingType = 0;
    component['currentIndex'] = -1;
    component.form = fb.group({
      downPayment: [1000],
      yearKms: [15000],
      termInMonths: [36]
    });
    const leaseArray = fb.array([
      fb.group({ downPayment: [1000], yearKms: [15000], termInMonths: [36] })
    ]);
    const loanArray = fb.array([]);
    component.form.setParent(fb.group({ lease: leaseArray, loan: loanArray }));
    const result = component.checkDuplicateLeaseLoanPricing();
    expect(result).toBe(true);
  });

  it('should detect duplicate sale pricing', () => {
    const array = fb.array([
      fb.group({ price: [120] }),
      fb.group({ price: [130] })
    ]);
    component.form = fb.group({ price: [120] });
    component['currentIndex'] = 1;
    component.form.setParent(fb.group({ sale: array }));
    const result = component.checkDuplicateSalePricing();
    expect(result).toBe(true);
  });

  it('should detect duplicate sale type', () => {
    const array = fb.array([
      fb.group({ type: ['b2b'] }),
      fb.group({ type: ['b2c'] })
    ]);
    component.form = fb.group({ type: ['b2b'] });
    component['currentIndex'] = 1;
    component.form.setParent(fb.group({ sale: array }));
    const result = component.checkDuplicateSaleType();
    expect(result).toBe(true);
  });

  it('should detect duplicate lease/loan ID', () => {
    const pricingId = 'DUPLICATE-ID';
    component.pricingType = 0;
    component['currentIndex'] = 1;
    component.form = fb.group({ pricingId: [pricingId] });

    const leaseArray = fb.array([
      fb.group({ pricingId: [pricingId] })
    ]);
    const loanArray = fb.array([]);
    const parent = fb.group({ lease: leaseArray, loan: loanArray, sale: fb.group({ pricingId: [pricingId] }) });
    component.form.setParent(parent);

    const result = component.checkDuplicateLeaseLoanId();
    expect(result).toBe(true);
  });

  it('should return false in checkDuplicateLeaseLoanPricing when pricingType is not Lease or Loan', () => {
    component.pricingType = PricingType.sale;
    component.form = new FormGroup({
      sale: new FormArray([])
    });

    const result = component['checkDuplicateLeaseLoanPricing']();
    expect(result).toBeFalse();
  });

  // ---------------- NUEVOS TESTS ----------------

  it('initializeData (loan) debe poner validadores y parchar valores cuando status=Edit', () => {
    component.pricingType = PricingType.loan;
    component.vat = 0.21;

    component.form = new FormGroup({
      pricingId: new FormControl(),
      annualMileageUnit: new FormControl(),
      yearKms: new FormControl(),
      termInMonths: new FormControl(),
      monthFee: new FormControl(),
      monthFeeExcludingTaxes: new FormControl(),
      debitInterest: new FormControl(),
      effectiveInterest: new FormControl(),
      totalAmountToBePaid: new FormControl(),
      excessMileageRate: new FormControl(),
      underMileageRate: new FormControl(),
      serviceRates: new FormControl(),
      downPayment: new FormControl(),
      vat: new FormControl()
    });

    component['status'] = FormStatus.Edit;
    component['editingPricing'] = {
      pricingId: 'P1',
      annualMileageUnit: 'KM',
      yearKms: 10000,
      termInMonths: 24,
      monthFee: 121,
      monthFeeExcludingTaxes: 100,
      debitInterest: 3.5,
      effectiveInterest: 4.2,
      totalAmountToBePaid: 1000,
      excessMileageRate: 0.1,
      underMileageRate: 0.05,
      serviceRates: [],
      downPayment: 0
    } as PricingDetail;

    component.mileageUnits = [{ value: 'KM', code: '1', field: undefined, tenant: undefined, id: undefined }];

    (component as any).initializeData();

    expect(component.form.get('debitInterest')?.hasValidator(Validators.required)).toBeTrue();
    expect(component.form.get('effectiveInterest')?.hasValidator(Validators.required)).toBeTrue();

    expect(component.form.get('annualMileageUnit')?.hasValidator(Validators.required)).toBeFalse();
    expect(component.form.get('yearKms')?.hasValidator(Validators.required)).toBeFalse();

    expect(component.form.get('pricingId')?.value).toBe('P1');
    expect(component.form.get('annualMileageUnit')?.value).toBe('KM');
    expect(component.form.get('yearKms')?.value).toBe(10000);
    expect(component.form.get('termInMonths')?.value).toBe(24);
    expect(component.form.get('vat')?.value).toBe(0.21);
  });

  it('checkDuplicateLeaseLoanPricing (loan) devuelve true si hay duplicado en lease o loan (≠ currentIndex)', () => {
    component.pricingType = PricingType.loan;
    component['currentIndex'] = 1;

    component.form = new FormGroup({
      downPayment: new FormControl(500),
      yearKms: new FormControl(15000),
      termInMonths: new FormControl(36)
    });

    const leaseArray = new FormArray([
      new FormGroup({ downPayment: new FormControl(500), yearKms: new FormControl(15000), termInMonths: new FormControl(36) }) // dup en lease
    ]);
    const loanArray = new FormArray([
      new FormGroup({ downPayment: new FormControl(999), termInMonths: new FormControl(12) }),
      new FormGroup({ downPayment: new FormControl(500), termInMonths: new FormControl(36) }) // idx 1 == currentIndex → NO cuenta
    ]);

    component.form.setParent(new FormGroup({ lease: leaseArray, loan: loanArray }));

    const result = component.checkDuplicateLeaseLoanPricing();
    expect(result).toBeTrue(); // por el duplicado en lease
  });

  it('checkDuplicateLeaseLoanPricing (loan) detecta duplicado en loan con índice distinto al actual', () => {
    component.pricingType = PricingType.loan;
    component['currentIndex'] = 0;

    component.form = new FormGroup({
      downPayment: new FormControl(500),
      yearKms: new FormControl(15000),
      termInMonths: new FormControl(36)
    });

    const leaseArray = new FormArray([]);
    const loanArray = new FormArray([
      new FormGroup({ downPayment: new FormControl(111), termInMonths: new FormControl(12) }),
      new FormGroup({ downPayment: new FormControl(500), termInMonths: new FormControl(36) }) // dup en idx 1 (≠ currentIndex)
    ]);

    component.form.setParent(new FormGroup({ lease: leaseArray, loan: loanArray }));

    expect(component.checkDuplicateLeaseLoanPricing()).toBeTrue();
  });

  it('checkDuplicateLeaseLoanId (loan) devuelve true si hay id duplicado en lease o sale (loan mismo índice no cuenta)', () => {
    component.pricingType = PricingType.loan;
    component['currentIndex'] = 1;

    const pricingId = 'DUP-ID';
    component.form = new FormGroup({ pricingId: new FormControl(pricingId) });

    const leaseArray = new FormArray([
      new FormGroup({ pricingId: new FormControl(pricingId) }) // dup en lease
    ]);
    const loanArray = new FormArray([
      new FormGroup({ pricingId: new FormControl('OTHER') }),
      new FormGroup({ pricingId: new FormControl(pricingId) }) // idx 1 == currentIndex → NO cuenta
    ]);
    const saleGroup = new FormGroup({ pricingId: new FormControl(pricingId) }); // dup en sale

    component.form.setParent(new FormGroup({ lease: leaseArray, loan: loanArray, sale: saleGroup }));

    expect(component.checkDuplicateLeaseLoanId()).toBeTrue();
  });

  it('suscripción editingPricingIdAction$ establece currentIndex, editingPricing e invoca initializeData', () => {
    component.pricingType = PricingType.lease;

    const initSpy = spyOn<any>(component, 'initializeData').and.callThrough();

    component.ngOnInit();

    ps.editingPricingIdAction$.next({
      type: PricingType.lease,
      index: 3,
      data: { pricingId: 'X' } as any
    });

    expect(component['currentIndex']).toBe(3);
    expect(component['editingPricing']).toEqual(jasmine.objectContaining({ pricingId: 'X' }));
    expect(initSpy).toHaveBeenCalled();
  });

});
