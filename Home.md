Ahora este:

import { Component, Input, OnDestroy, OnInit } from "@angular/core";
import { Subscription } from "rxjs";
import { CountryDelegation } from './countryDelegation'
import { PaginationInfo, PaginationInfoAPIHeader } from "../../core/common";
import { PageEvent } from '@angular/material/paginator';
import { CountryDelegationService } from "./countryDelegation.service";
import { EntityTrackerError } from "../../core/entityTrackerError";
import { SimpleDialogComponent } from "../../shared/simple-dialog/simple-dialog.component";
import { MatDialog } from "@angular/material/dialog";
import { ActivatedRoute, Router } from "@angular/router";
import { ComponentBase } from "src/app/core/componentBase";


@Component({
  selector: 'pm-country-delegations',
  templateUrl: './countryDelegation.component.html'
})
export class CountryDelegationComponent extends ComponentBase implements OnInit, OnDestroy {
  // @Input() ownerCode: string = "ALL";
  pageEvent: PageEvent | undefined;
  pageTitle = 'Product List';
  imageWidth = 50;
  imageMargin = 2;
  showImage = false;
  errorMessage = '';
  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  ownerCode: string | null | undefined;
  private _listFilter = '';
  deleteSub: Subscription|undefined;
  get listFilter(): string {
    return this._listFilter;
  }
  set listFilter(value: string) {
    this._listFilter = value;
    this.filteredCountryDelegations = this.performFilter(value);
  }

  filteredCountryDelegations: CountryDelegation[] = [];
  countryDelegations: CountryDelegation[] = [];
  paginatedInfo: PaginationInfo | undefined;

  constructor(private route: ActivatedRoute,private router:Router,private countryDelegationService: CountryDelegationService, dialog: MatDialog) {
    super(dialog);
  }

  performFilter(filterBy: string): CountryDelegation[] {
    filterBy = filterBy.toLocaleLowerCase();
    return this.countryDelegations.filter((product: CountryDelegation) =>
      product.awsAccessKeyId?.toLocaleLowerCase().includes(filterBy));
  }

  toggleImage(): void {
    this.showImage = !this.showImage;
  }

  ngOnInit(): void {
    this.sub2 = this.route.parent!.data.subscribe(data => {
      this.ownerCode = data['ownerDataResolver'].owner?.countryCode;
      if (this.ownerCode) {
        this.getData(1, 10, this.ownerCode);
      } 
    });
  }

  getData(page: number = 1, pageSize: number = 10, ownerCode: string = "ALL") {
    console.log('countryDelegationlistcomponent:getData');
    this.sub = this.countryDelegationService.getAllCountryDelegation(ownerCode).subscribe(resp => {
      var headerPagination = resp.headers.get('X-Pagination');
      if (headerPagination) {
        const pageInfoAPIHeader: PaginationInfoAPIHeader = JSON.parse(headerPagination)
        if (pageInfoAPIHeader != undefined) {
          //Current page comes from the parameter when you are performing the filter
          this.paginatedInfo = new PaginationInfo(1, pageInfoAPIHeader.totalPages, pageInfoAPIHeader.pageSize, pageInfoAPIHeader.totalCount);
        }
        console.log("x-pagination: " + headerPagination);
      }

      this.countryDelegations = resp.body!;
      this.filteredCountryDelegations = this.countryDelegations;
    });
  }

  onPaginateChange(event: PageEvent) {

    let page = event.pageIndex;

    let size = event.pageSize;

    page = page + 1;
  }

  ngOnDestroy(): void {
    if(this.sub)
      this.sub.unsubscribe();
    if(this.sub2)
      this.sub2?.unsubscribe();
    if (this.deleteSub!=undefined)
      this.deleteSub.unsubscribe();
  }

  deleteCountryDelegation(id: number|undefined) {
    if (id === 0 || id === undefined || (!this.ownerCode)){
      // Don't delete, it was never saved.
      this.getData();
    } else {
      if (confirm(`Really delete the country delegation: ${id}?`)) {
        this.deleteSub = this.countryDelegationService.deleteCountryDelegation(this.ownerCode,id).subscribe(
          {
            next: () => { this.getData(1,10,this.ownerCode!); this.openDialog(`Country delegation ${id} deleted correctly`) },
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
    }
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
import { CountryDelegationComponent } from './countryDelegation.component';

describe('CountryDelegationComponent', () => {
  let component: CountryDelegationComponent;
  let fixture: ComponentFixture<CountryDelegationComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ CountryDelegationComponent ],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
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

    fixture = TestBed.createComponent(CountryDelegationComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
