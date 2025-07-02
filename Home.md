Tengo estos tests:

import { ComponentFixture, TestBed } from '@angular/core/testing';

import { PricingOrchestratorComponent } from './pricing-orchestrator.component';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { FormGroup, FormControl, FormArray } from '@angular/forms';
import { of } from 'rxjs';
import { PricingService } from '../pricing-modification.service';
import { PricingType } from 'src/app/enums/pricingType';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { SalePriceDetail } from '../../campaign-detail';

fdescribe('PricingOrchestratorComponent', () => {
  let component: PricingOrchestratorComponent;
  let fixture: ComponentFixture<PricingOrchestratorComponent>;
  let mockService;

  mockService = jasmine.createSpyObj(['setFormStatus', 'setCurrentPricing']);

  beforeEach(() => {
    TestBed.configureTestingModule({
      declarations: [PricingOrchestratorComponent],
      providers: [
        { provide: PricingService, useValue: mockService },
        provideHttpClient(withInterceptorsFromDi()),
        provideHttpClientTesting(),
      ]
    });

    mockService.editingPricingIdAction$ = of();
    mockService.formStatusAction$ = of();

    fixture = TestBed.createComponent(PricingOrchestratorComponent);
    component = fixture.componentInstance;
    component.pricingType = PricingType.lease;
    component.form = new FormGroup(
      {
        lease: new FormArray([new FormGroup({})]),
        loan: new FormArray([new FormGroup({})]),
        sale: new FormArray([new FormGroup({})])
      }
    );
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  describe('backend', () => {

    it('should call setFormStatus and setCurrentPricing on addItem()', () => {
      component.addItem();

      expect(mockService.setFormStatus).toHaveBeenCalledWith(jasmine.anything(), PricingType.lease);
      expect(mockService.setCurrentPricing).toHaveBeenCalledWith({
        index: -1,
        data: undefined,
        type: PricingType.lease
      });
    });

    it('should call setFormStatus and setCurrentPricing on cancelEdit()', () => {
      component.cancelEdit();

      expect(mockService.setFormStatus).toHaveBeenCalledWith(jasmine.anything(), PricingType.lease);
      expect(mockService.setCurrentPricing).toHaveBeenCalledWith({
        index: -1,
        data: undefined,
        type: PricingType.lease
      });
    });

    it('should add pricingData to FormArray data when status is New in saveItem()', () => {
      component.status = FormStatus.New;

      const pricingData: SalePriceDetail = {
        price: 14000,
        priceExcludingTaxes: 12000,
        type: 'b2c',
        pricingId: '123'
      }

      const spyAddFAData = spyOn<any>(component, 'addFAData').and.callThrough();
      const spyUpdateFAData = spyOn<any>(component, 'updateFAData').and.callThrough();
      component.saveItem(pricingData);

      fixture.detectChanges();

      expect(spyUpdateFAData).toHaveBeenCalledTimes(0);
      expect(spyAddFAData).toHaveBeenCalledWith(pricingData);
      expect(mockService.setFormStatus).toHaveBeenCalled();
      expect(mockService.setCurrentPricing).toHaveBeenCalled();
    });

    it('should update pricingData in FormArray data when status is Edit and currentIndex >- 1 in saveItem()', () => {
      component.status = FormStatus.Edit;
      component.currentIndex = 0;

      const pricingData: SalePriceDetail = {
        price: 14000,
        priceExcludingTaxes: 12000,
        type: 'b2c',
        pricingId: '123'
      }

      const spyAddFAData = spyOn<any>(component, 'addFAData').and.callThrough();
      const spyUpdateFAData = spyOn<any>(component, 'updateFAData').and.callThrough();
      component.saveItem(pricingData);

      fixture.detectChanges();

      expect(spyAddFAData).toHaveBeenCalledTimes(0);
      expect(spyUpdateFAData).toHaveBeenCalledWith(component.currentIndex, pricingData);
      expect(mockService.setFormStatus).toHaveBeenCalled();
      expect(mockService.setCurrentPricing).toHaveBeenCalled();
    });

    it('should setFormStatus and setCurrentPricing but not call to updateFAData when status is Edit and currentIndex ==- 1 in saveItem()', () => {
      component.status = FormStatus.Edit;
      component.currentIndex = -1;

      const pricingData: SalePriceDetail = {
        price: 14000,
        priceExcludingTaxes: 12000,
        type: 'b2c',
        pricingId: '123'
      }

      const spyAddFAData = spyOn<any>(component, 'addFAData').and.callThrough();
      const spyUpdateFAData = spyOn<any>(component, 'updateFAData').and.callThrough();
      component.saveItem(pricingData);

      fixture.detectChanges();

      expect(spyAddFAData).toHaveBeenCalledTimes(0);
      expect(spyUpdateFAData).toHaveBeenCalledTimes(0);
      expect(mockService.setFormStatus).toHaveBeenCalled();
      expect(mockService.setCurrentPricing).toHaveBeenCalled();
    });

    // it('should call to setFormStatus and setCurrentPricing when editingPrice exists in editItem()', () => {
    //   component.pricingType = PricingType.sale;
    //   component.status = FormStatus.Edit;

    //   const pricingData: SalePriceDetail = {
    //     price: 14000,
    //     priceExcludingTaxes: 12000,
    //     type: 'b2c',
    //     pricingId: '123'
    //   }

    //   expect(mockService.setFormStatus).toHaveBeenCalledOnceWith(FormStatus.Edit, PricingType.sale);
    //   expect(mockService.setCurrentPricing).toHaveBeenCalled();
    // });

    it('should not call methods when editingPrice does not exists in editItem()', () => {
      component.status = FormStatus.Edit;
      component.editItem(8);

      fixture.detectChanges();

      expect(mockService.setFormStatus).toHaveBeenCalledTimes(0);
      expect(mockService.setCurrentPricing).toHaveBeenCalledTimes(0);
    });

  });

});

Por qué el test 'should not call methods when editingPrice does not exists in editItem()' funcionaba bien pero ahora, cada vez que lo ejecuto me dice:

Expected spy unknown.setFormStatus to have been called 0 times. It was called 5 times.

y subiendo?