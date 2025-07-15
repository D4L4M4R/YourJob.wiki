Ahora este:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { CountryDelegation } from './countryDelegation';
import { CountryDelegationService } from './countryDelegation.service';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { SimpleDialogComponent } from 'src/app/shared/simple-dialog/simple-dialog.component';
import { MatDialog } from '@angular/material/dialog';


@Component({
  templateUrl: './countryDelegation-detail.component.html',
})
export class CountryDelegationDetailComponent implements OnInit, OnDestroy {
  pageTitle = ' Detail';
  errorMessage = '';
  countryDelegation: CountryDelegation | undefined;
  ownerCode : string = "ALL";
  countryDelegationId:string | undefined;
  sub: Subscription | undefined;
  sub2: Subscription | undefined;

  constructor(private route: ActivatedRoute,
    private dialog: MatDialog,
    private router: Router,
    private countryDelegationService: CountryDelegationService) {
  }
  ngOnDestroy(): void {
    if (this.sub !== undefined)
      this.sub.unsubscribe();
    if (this.sub2 !== undefined)
      this.sub2.unsubscribe();
  }

  ngOnInit(): void {
    this.countryDelegationId = String(this.route.snapshot.paramMap.get('id'));
    this.sub = this.route.parent!.data.subscribe(data => {
      this.ownerCode = data['ownerDataResolver'].owner?.countryCode;
      if (this.countryDelegationId) {
        this.getProduct(this.countryDelegationId);
      }
    });     
  }

  getProduct(id: string): void {
    this.sub2 = this.countryDelegationService.getOneCountryDelegation(this.ownerCode, id).subscribe({
      next: countryDelegation => this.countryDelegation = <CountryDelegation>countryDelegation,
      error: err => { this.openDialog((<EntityTrackerError>err)?.friendlyMessage??'Some error')}
    });
  }
  private openDialog(message: string): void {
    this.dialog.open(SimpleDialogComponent, {
        data: message
    });
  }
  onBack(): void {
    this.router.navigate(['/owners/',this.ownerCode,'countryDelegations']);
  }
  onNavigateToEmails(): void {
    this.router.navigate(['/owners/',this.ownerCode,'countryDelegationsEmail',this.countryDelegationId],
    {
      queryParams: { cdName: this.countryDelegation?.marketplaceDelegationName }
    });
  }
}

Tengo esto:


import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { CountryDelegationDetailComponent } from './countryDelegation-detail.component';

describe('CountryDelegationDetailComponent', () => {
  let component: CountryDelegationDetailComponent;
  let fixture: ComponentFixture<CountryDelegationDetailComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ CountryDelegationDetailComponent ],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            snapshot:{
              paramMap: { get: () => 'id' }
            },            
            parent: {
                  data: of({ resolvedData: { campaignDetail: {}, error: null } })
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

    fixture = TestBed.createComponent(CountryDelegationDetailComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
