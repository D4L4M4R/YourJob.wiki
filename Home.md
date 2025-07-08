De este componente:

import { Component, OnInit, Output, EventEmitter, Input, OnDestroy, ElementRef, ViewChild } from '@angular/core';
import { Country, Marketplace, Owner, OwnerQueryProcessed } from './owner';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { OwnersService } from './owners.service';
import { MatDialog } from '@angular/material/dialog';
import { SimpleDialogComponent } from '../simple-dialog/simple-dialog.component';
import { Subscription, combineLatest, of, switchMap } from 'rxjs';
import { ActivatedRoute, ParamMap } from '@angular/router';
import { animateChild, query, transition, trigger, useAnimation } from '@angular/animations';
import { transitionAnimationOut } from './animations';
import { FormGroup, FormGroupDirective } from '@angular/forms';
import { AuthService } from 'src/app/core/auth.service';
import { HttpClient } from '@angular/common/http';


@Component({
  selector: 'pm-owners',
  providers: [FormGroupDirective],
  templateUrl: './owners.component.html',
  animations: [
    trigger('ngIfAnimation', [
      transition(':enter, :leave', [
        query('@*', animateChild())
      ])
    ]),
    trigger('easeInOut', [
      transition('void => *', [
        useAnimation(transitionAnimationOut, {
          params: {
            opacitystart : 0,
            opacityend : 1
          }
        })         
      ]),
      transition('* => void', [
        useAnimation(transitionAnimationOut, {
          params: {
            opacitystart : 1,
            opacityend : 0
          }
        })   
      ])
    ])
  ]
})
export class OwnersComponent implements OnInit, OnDestroy {
  @Input() showCountries: boolean = true;
  @Input() showFirstLabel: boolean = true;
  @Input() firstLabel: string = "ALL";
  @Input() showMarketplaces: boolean = true;
  @Input() showBrands: boolean = false;
  @Input() useMarketplaceId: boolean = false;
  @Input() ownerRequired: boolean = false;
  @Input() countryRequired: boolean = false;
  @Input() form: FormGroup | undefined;
  @Input() submitted: boolean = false;
  @Output() onDataPopulated = new EventEmitter();
  @ViewChild('ownersInput') ownersInput!: ElementRef<HTMLInputElement>;

  private _ownerId: string = '';
  public get ownerId(): string {
    return this._ownerId;
  }
  public set ownerId(value: string) {
    this._ownerId = value;
  }
  countryId: string = '';
  marketplaceId: string = '';
  brand: string = '';
  owners: Owner[] = []; 
  countries : Country[] = [];
  sub: Subscription | undefined;
  subSub: Subscription | undefined;
  constructor(private http: HttpClient,public dialog: MatDialog, private ownersService: OwnersService, private route:ActivatedRoute, private authService:AuthService){   
  }      
  
  loading:boolean = false;
  loadingCountries:boolean = false;
  loadingMarketplaces:boolean = false;
  loadingBrands:boolean = false;
  private initialized: boolean = false;
  ngOnInit(): void {    
    this.loading = true;
    this.sub = this.ownersService.getOwners().pipe(
      switchMap((data) =>
      {
        this.owners = <Owner[]>data; 
        this.loading = false;
        this.resetCountriesMarketplaces(); 
        return this.route.queryParamMap;
      })
    ).subscribe((params) =>
    {
       let qsProcessed = this.processQueryString(params);  
       //No query string processed
       if(!qsProcessed)
       {
          //If he only have an owner -> load related data
          if(this.owners?.length===1 && (!this.ownerId || this.ownerId===''))
          {
            this.ownerId = this.owners[0].code;
            //Not to send event to parent
            this.ownersService.onOwnerChange(this.ownerId, this.useMarketplaceId);            
          }
          //I just finished here
          else
          {
            if(!this.initialized)
            {
              this.initialized = true;             
              //Indicate start processing the local querystring
              this.ownersService.onOwnerQueryParameterFinished(new OwnerQueryProcessed(this.owners?.length > 1, false, this.authService.isAdmin())); 
            }
          }
       } 
       else
       {
        //Set in parent the values
        this.parentNewCriteriaEvent();
       }

    });
    //When owner changes -> reload countries, marketplaces and brands
    let vm$= combineLatest([
      this.showCountries ? this.ownersService.countries$:of([]),
      this.showMarketplaces ? this.ownersService.marketplaces$:of([]),
      this.showBrands ? this.ownersService.brands$:of([])
    ]);
    this.subSub= vm$.subscribe(   
    {
      next: (data) => {
        this.sendCountries(data[0],this.countryId);
        this.sendMarketplaces(data[1],this.marketplaceId);
        this.sendBrands(data[2], this.brand);     
        if(!this.initialized)
        {
          this.initialized = true;
          this.ownersService.onOwnerQueryParameterFinished(new OwnerQueryProcessed(this.owners?.length > 1, false, this.authService.isAdmin())); 
        }
      }
    });
  }   
  //if we have ownerId in query string, set it
  private processQueryString(params:ParamMap):boolean {
    if (this.owners?.length > 0) {
      let ownerIdParam = params.get('ownerId');
      if (ownerIdParam) {
        this.ownerId = ownerIdParam;
        if (this.ownerId !== '' && this.ownerId !== undefined) {
          this.marketplaceId = params.get('marketplaceDelegationId') ?? '';
          this.countryId = params.get('countryId') ?? '';
          this.brand = params.get('brandSelected') ?? '';
          //To bring the info!
          this.ownersService.onOwnerChange(this.ownerId, this.useMarketplaceId);          
          return true;
        }        
      }
    }
    return false;
  }

  onLoadError(error: EntityTrackerError): void {
    console.log(error);
    this.openDialog('0', '0', error.friendlyMessage!);
    this.loading = false;
    this.loadingCountries=false;
    this.loadingMarketplaces=false;
    this.loadingBrands = false;
  }
  openDialog(enterAnimationDuration: string, exitAnimationDuration: string, message: string): void {
    this.dialog.open(SimpleDialogComponent, {
      data: message
    });
  }
  //What to do when we receive an event with a new marketplace
  assignMarketplace($event: string) {
    if(this.marketplaceId!==$event && this.marketplaceId!=null && $event!=null)
    {
      this.marketplaceId = $event;
      this.parentNewCriteriaEvent();
    }
  }
  //What to do when we receive an event with a new country
  assignCountry($event: string) {
    if(this.countryId!==$event && this.countryId!=null && $event!=null)
    {
      this.countryId = $event;
      this.parentNewCriteriaEvent();
    }
  }
   //What to do when we receive an event with a new marketplace
  assignBrand($event: string) {
    if(this.brand!==$event && this.brand!=null && $event!=null)
    {
      this.brand = $event;
      this.parentNewCriteriaEvent();
    }
  }
  //When combo owner changes
  onChange($event: Event) {
    this.changeOwner(true);
    this.parentNewCriteriaEvent();
  }
  private changeOwner(setDirty:boolean = false) {
    if (this.showMarketplaces && this.ownerId) {
      this.loadingMarketplaces = true;
    }
    if (this.showCountries && this.ownerId) {
      this.loadingCountries = true;
    }
    if (this.showBrands && this.ownerId) {
      this.loadingBrands = true;
    }
    //Reset with ALL is not an owner, clean up
    this.resetCountriesMarketplaces();
    this.ownersService.onOwnerChange(this.ownerId, this.useMarketplaceId);     
  }
  private sendMarketplaces(data: EntityTrackerError | Marketplace[], marketplaceId: string | undefined) {
    this.loadingMarketplaces = false;
    let marketplaces = <Marketplace[]>data;
    if (marketplaces.length === 1 && !marketplaceId) {
      marketplaceId = marketplaces[0].code;
    }
    if (marketplaceId || marketplaces) {
      //Send event to the marketplace component to set the marketplace in the combo
      this.ownersService.onMarketplaceChanged(marketplaceId ?? '', marketplaces);
    }
  }
  
  private sendCountries(data: EntityTrackerError | Country[], countryId: string | undefined) {
    this.loadingCountries = false;
    this.countries = <Country[]>data;
    if (this.countries.length === 1 && !countryId) {
      countryId = this.countries[0].code;
    }
    if (countryId || this.countries) {
      //Send event to the country component to set the country in the combo
      this.ownersService.onCountryChanged(countryId ?? '', this.countries);
    }    
  }

  private sendBrands(data: string[], brand: string | undefined) {
    this.loadingBrands = false;
    let brands = <string[]>data;
    if (brands.length === 1 && !brand) {
      brand = brands[0];
    }
    if (brand || brands) {
      //Send event to the country component to set the country in the combo
      this.ownersService.onBrandChanged(brand ?? '', brands);
    }
    return brand;
  }

  parentNewCriteriaEvent(setDirty:boolean=true) {
    if(this.brand === undefined || this.brand === null)
      this.brand = '';
    this.onDataPopulated.next({ ownerId: this.ownerId, countryId: this.countryId, marketplaceId: this.marketplaceId, brand: this.brand, setDirty: setDirty });
  }
  ngOnDestroy(): void {
    if(this.sub)
      this.sub.unsubscribe();      
    if(this.subSub)
      this.subSub.unsubscribe();    
  }
  resetCountriesMarketplaces() {
    this.marketplaceId='';
    this.countryId='';
    this.brand='';    
    this.ownersService.onCountryChanged('',[]);
    this.ownersService.onMarketplaceChanged('',[]);
    this.ownersService.onBrandChanged('',[]);
  }
}
 
Necesito cubrir el método onLoadError, openDialog y assignBrand
