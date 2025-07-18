Ahora de este:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { CountriesService } from './countries.service';
import { Country } from './country';

@Component({
  templateUrl: './countries-detail.component.html',
})
export class CountriesDetailComponent implements OnInit, OnDestroy {
  pageTitle = ' Detail';
  errorMessage = '';
  country: Country | undefined;
  ownerCode : string = "ALL";
  sub: Subscription|undefined;

  constructor(private route: ActivatedRoute,
    private router: Router,
    private countriesService: CountriesService) {
  }

  ngOnInit(): void {
    const countryCode = String(this.route.snapshot.paramMap.get('countryCode'));
    this.ownerCode = String(this.route.snapshot.paramMap.get('code'));
    if (countryCode) {
      this.getProduct(countryCode);
    }
  }

  getProduct(countryCode: string): void {
    this.countriesService.getOneCountry(this.ownerCode, countryCode).subscribe({
      next: country => this.country = <Country>country,
      error: err => this.errorMessage = err
    });
  }

  onBack(): void {
    this.router.navigate(['/owners/'+this.ownerCode]);
  }
  
  ngOnDestroy(): void {
    if(this.sub)
        this.sub.unsubscribe();
  }
}

Necesito cubrir getProduct, onBack y ngOnDestroy

Ya tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { CountriesDetailComponent } from './countries-detail.component';

describe('CountriesDetailComponent', () => {
  let component: CountriesDetailComponent;
  let fixture: ComponentFixture<CountriesDetailComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ CountriesDetailComponent ],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            snapshot: {
              paramMap: { get: () => 'mockMarketplaceId' },
            },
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

    fixture = TestBed.createComponent(CountriesDetailComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
