Ahora este componente:

import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { FormArray, FormGroup } from '@angular/forms';

@Component({
  selector: 'pm-special-offer-text',
  templateUrl: './special-offer-text.component.html'
})
export class SpecialOfferTextComponent implements OnInit {

  @Input() i:number = 0;
  @Input() formGroup!: FormGroup;
  @Input() offersArray:FormArray | undefined;
  @Output() onActionInText = new EventEmitter();
  constructor() { }

  ngOnInit(): void {
  }
  
  getTextsFormGroupControls(i: number) {
    if(this.offersArray){
      let specialOffersFieldsFA = this.offersArray.at(i) as FormGroup;
      let offersTextFieldsFA = specialOffersFieldsFA.get('offersTextFields') as FormArray;
      let controls = offersTextFieldsFA.controls;
      return controls;
    }
    return null;    
  }
  getFormGroup(textIndex : number):FormGroup | null{
    if(this.offersArray){
      let specialOffersFieldsFA = this.offersArray.at(this.i) as FormGroup;
      let offersTextFieldsFA = specialOffersFieldsFA.get('offersTextFields') as FormArray;
      return offersTextFieldsFA.at(textIndex) as FormGroup;
    }
    return null;
  }
  removeText(offerIndex: number, textIndex: number): void {
    this.onActionInText.next({offerIndex : offerIndex, textIndex: textIndex});
  }

}


Ya tengo esto:




import { ComponentFixture, TestBed, fakeAsync } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { SpecialOfferTextComponent } from './special-offer-text.component';

describe('SpecialOfferTextComponent', () => {
  let component: SpecialOfferTextComponent;
  let fixture: ComponentFixture<SpecialOfferTextComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ SpecialOfferTextComponent ],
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
});



import { ComponentFixture, TestBed, fakeAsync } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { SpecialOfferTextComponent } from './special-offer-text.component';

describe('SpecialOfferTextComponent', () => {
  let component: SpecialOfferTextComponent;
  let fixture: ComponentFixture<SpecialOfferTextComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ SpecialOfferTextComponent ],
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
});
