Ahora de este:

import { Component, OnDestroy, OnInit } from "@angular/core";
import { Subscription } from "rxjs";
import { PaginationInfo, PaginationInfoAPIHeader } from "../../core/common";
import { PageEvent } from '@angular/material/paginator';
import { EntityTrackerError } from "../../core/entityTrackerError";
import { MatDialog } from "@angular/material/dialog";
import { CountriesService } from "./countries.service";
import { Country } from "./country";
import { ActivatedRoute } from "@angular/router";
import { ComponentBase } from "src/app/core/componentBase";


@Component({
  selector: 'pm-countries-list',
  templateUrl: './countries-list.component.html'
})
export class CountriesListComponent extends ComponentBase implements OnInit, OnDestroy {
  pageEvent: PageEvent | undefined;
  pageTitle = 'Countries';
  imageWidth = 50;
  imageMargin = 2;
  showImage = false;
  errorMessage = '';
  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  sub3: Subscription | undefined;
  subQuery: Subscription | undefined;
  private _listFilter = '';
  get listFilter(): string {
    return this._listFilter;
  }
  set listFilter(value: string) {
    this._listFilter = value;
    this.filteredCountries = this.performFilter(value);
  }

  filteredCountries: Country[] = [];
  countries: Country[] = [];
  paginatedInfo: PaginationInfo | undefined;
  ownerCode: string | null | undefined;
  constructor(private route: ActivatedRoute,private countriesService: CountriesService, dialog: MatDialog) {
    super(dialog);
  }

  performFilter(filterBy: string): Country[] {
    filterBy = filterBy.toLocaleLowerCase();
    return this.countries.filter((product: Country) =>
      product.Name?.toLocaleLowerCase().includes(filterBy));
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
    console.log('countrylistcomponent:getData');
    this.sub = this.countriesService.getAllCountries(ownerCode).subscribe(resp => {
      var headerPagination = resp.headers.get('X-Pagination');
      if (headerPagination) {
        const pageInfoAPIHeader: PaginationInfoAPIHeader = JSON.parse(headerPagination)
        if (pageInfoAPIHeader != undefined) {
          //Current page comes from the parameter when you are performing the filter
          this.paginatedInfo = new PaginationInfo(1, pageInfoAPIHeader.totalPages, pageInfoAPIHeader.pageSize, pageInfoAPIHeader.totalCount);
        }
        console.log("x-pagination: " + headerPagination);
      }

      this.countries = resp.body!;
      this.filteredCountries = this.countries;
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
      this.sub2.unsubscribe();
    if(this.sub3)
      this.sub3.unsubscribe();
    if(this.subQuery)
      this.subQuery?.unsubscribe();
  }

  deleteCountry(code: string|undefined) {
    if (code === '0' || code === undefined || (!this.ownerCode)) {
      // Don't delete, it was never saved.
      this.getData();
    } else {
      if (confirm(`Really delete the country: ${code}?`)) {
        this.sub3 = this.countriesService.deleteCountry(this.ownerCode,code).subscribe(
          {
            next: () => { this.getData(0,10,this.ownerCode!); this.openDialog(`Country ${code} deleted correctly`) },
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
    }
  }
}

Necesito cubrir los metodos performFilter, getData, onPaginateChange, ngOnDestroy y deleteCountry. Los quiero todos seguidos para copiar y pegar

Tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { CountriesListComponent } from './countries-list.component';

describe('CountriesListComponent', () => {
  let component: CountriesListComponent;
  let fixture: ComponentFixture<CountriesListComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ CountriesListComponent ],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
              data: of({ ownerDataResolver: {  } })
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

    fixture = TestBed.createComponent(CountriesListComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
