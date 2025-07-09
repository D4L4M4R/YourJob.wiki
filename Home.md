Lo tengo así:

import { ComponentFixture, TestBed, fakeAsync } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { SpecialOfferTextComponent } from './special-offer-text.component';
import { FormArray, FormGroup } from '@angular/forms';

fdescribe('SpecialOfferTextComponent', () => {
  let component: SpecialOfferTextComponent;
  let fixture: ComponentFixture<SpecialOfferTextComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [SpecialOfferTextComponent],
      providers: [
        DatePipe,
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
    })
      .compileComponents();

    fixture = TestBed.createComponent(SpecialOfferTextComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should return controls of offersTextFields from offersArray', () => {
    const offersTextFields = new FormArray([
      new FormGroup({}),
      new FormGroup({})
    ]);
    const offerGroup = new FormGroup({
      offersTextFields: offersTextFields
    });

    component.offersArray = new FormArray([offerGroup]);
    const controls = component.getTextsFormGroupControls(0);
    expect(controls?.length).toBe(2);
  });


  it('should return FormGroup from offersTextFields at given textIndex', () => {
    const textGroup = new FormGroup({});
    const offersTextFields = new FormArray([textGroup]);
    const offerGroup = new FormGroup({
      offersTextFields: offersTextFields
    });

    component.offersArray = new FormArray([offerGroup]);
    component.i = 0;
    const result = component.getFormGroup(0);
    expect(result).toBe(textGroup);
  });

  it('should emit onActionInText event when removeText is called', () => {
    spyOn(component.onActionInText, 'emit');

    component.removeText(1, 2);

    expect(component.onActionInText.emit).toHaveBeenCalledWith({ offerIndex: 1, textIndex: 2 });
  });


  it('should return null if offersArray is undefined', () => {
    component.offersArray = undefined;
    const result = component.getTextsFormGroupControls(0);
    expect(result).toBeNull();
  });

  it('should return null if offersArray is undefined', () => {
    component.offersArray = undefined;
    const result = component.getFormGroup(0);
    expect(result).toBeNull();
  });

});


Pero me sigue dando el error:

[SpecialOfferTextComponent](http://localhost:9876/context.html?spec=SpecialOfferTextComponent) > [should emit onActionInText event when removeText is called](http://localhost:9876/context.html?spec=SpecialOfferTextComponent%20should%20emit%20onActionInText%20event%20when%20removeText%20is%20called)
Expected spy emit to have been called with:
  [ Object({ offerIndex: 1, textIndex: 2 }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/special-offer-text/special-offer-text.component.spec.ts:95:43)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)