
Ahora este:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Subscription } from 'rxjs';
import { ActivatedRoute, Router } from '@angular/router';
import { EntityTrackerError } from '../../core/entityTrackerError';
import { MatDialog } from '@angular/material/dialog';
import { Country } from './country';
import { CountriesService } from './countries.service';
import { ComponentBase } from 'src/app/core/componentBase';

@Component({
  selector: 'pm-country',
  templateUrl: './country.component.html'
})
export class CountryComponent extends ComponentBase implements OnInit, OnDestroy {
  pageTitle : string = 'Country Management';
  country = new Country();
  private sub: Subscription | undefined;
  private sub2: Subscription | undefined;
  private sub3: Subscription | undefined;
  private sub4: Subscription | undefined;
  private sub5: Subscription | undefined;
  errorMessage: any;
  ownerCode : string = "";

  constructor(private route: ActivatedRoute,
    dialog: MatDialog,
    private router: Router,
    private fb: FormBuilder, 
    private service: CountriesService) {
      super(dialog);
  }
  countryForm!: FormGroup;

  type = 'Other';
  ngOnDestroy(): void {
    if(this.sub)
      this.sub.unsubscribe();
    if(this.sub2)
      this.sub2.unsubscribe();
    if(this.sub3)
      this.sub3.unsubscribe();
    if(this.sub4)
      this.sub4.unsubscribe();
    if(this.sub5)
      this.sub5.unsubscribe();
  }
  ngOnInit(): void {
    this.initReactiveForm();  
    this.sub = this.route.parent!.paramMap.subscribe(data => {
      this.ownerCode = data.get('code')!;
      this.sub2 = this.route.paramMap.subscribe(
        params => {
          const countryCode = params.get('countryCode');
          if(countryCode && countryCode!=="0")
          {
              //Guard in place never null
              this.getCountry(this.ownerCode!, countryCode!);
          }
        }
      );
    });
  }
  initReactiveForm() {
    this.countryForm = this.fb.group(
      {
        active: false,
        countryCode: ['', [Validators.required,Validators.maxLength(5)]],
        name: ['', [Validators.required,Validators.maxLength(15)]],
        locale: ['', [Validators.required,Validators.maxLength(5)]],
        useIDFFunnel: false
      }
    )
  }
  getCountry(ownerCode:string, countryCode:string) {
    this.sub3 = this.service.getOneCountry(ownerCode, countryCode)
    .subscribe(
      {
        next : (country) => this.displayCountry(<Country>country),
        error : (error : EntityTrackerError) => this.onSaveError(error)
      }
    );
  }
  displayCountry(country: Country): void {
    if (this.countryForm) {
      this.countryForm.reset();
    }
    this.country = country;

    if (this.country.CountryCode == undefined) {
      this.pageTitle = 'Add Country';
    } else {
      this.pageTitle = `Edit Country: ${this.country.Name}`;
    }

    // Update the data on the form -> reset to manage the disabled
    this.countryForm.reset({
       countryCode: this.country.CountryCode === undefined ? { value: this.country.CountryCode, disabled: false } : { value: this.country.CountryCode, disabled: true },
       name:this.country.Name,
       locale:this.country.Locale,
       active:this.country.Active,
       useIDFFunnel:this.country.UseIDFFunnel    
    });
  }

  mapCountry(countryForm: any): Country {

    let newCountry = new Country(
        this.ownerCode,
        this.countryForm.value['countryCode'],
        this.countryForm.value['name'],
        this.countryForm.value['locale'],
        this.countryForm.value['active']??false,
        this.countryForm.value['useIDFFunnel']??false      
        );
    return <Country>newCountry;
  }

  onSubmit() {
    if(this.countryForm.valid)
    {
      let newCountry = this.mapCountry(this.countryForm);
      const p = { ...this.country, ...newCountry };
      if(this.country == undefined || this.country.CountryCode == '')
      {
        this.sub4 = this.service.saveCountry(p).subscribe(
          {
            next : (data) => this.onSaveComplete(<Country>data),
            error : (error : EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
      else
      {
        //Original Code
        p.CountryCode = this.country!.CountryCode;
        this.sub5 = this.service.updateCountry(p).subscribe(
          {
            next : (data) => this.onSaveComplete(<Country>data),
            error : (error : EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
    }
    else
    {
      this.openDialog('Review the required parameters');
    }
    
  } 

  onSaveComplete(data:Country) {
    this.countryForm.reset();
    this.navigateToCountries();
    this.openDialog(`New country saved correctly`);
  }

  onBack(): void {
    this.navigateToCountries();
  }
  private navigateToCountries()
  {
    this.router.navigate(['/owners/'+this.ownerCode,'countries']);
  }
}

Necesito tests para getCountry, ngOnDestroy, displayCountry, mapCountry, onSubmit y onSaveComplete

Tengo esto preparado:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { CountryComponent } from './country.component';

describe('CountryComponent', () => {
  let component: CountryComponent;
  let fixture: ComponentFixture<CountryComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ CountryComponent ],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({  }),
            parent: {
              paramMap: of({ code: 'ES' })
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

    fixture = TestBed.createComponent(CountryComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
