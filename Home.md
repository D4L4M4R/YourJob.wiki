Me puedes generar los tests para este componente?

import { Component, OnInit, Output, EventEmitter, Input, OnDestroy } from '@angular/core';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { MatDialog } from '@angular/material/dialog';
import { SimpleDialogComponent } from '../simple-dialog/simple-dialog.component';
import { Subscription } from 'rxjs';
import { CarMarketplaceService } from './carMarketplace.service';
import { Marketplace } from '../owners/owner';
import { PartnersService } from 'src/app/partners/partners.service';
import { OwnersService } from '../owners/owners.service';

@Component({
  selector: 'pm-carMarketplace',
  templateUrl: './carMarketplace.component.html'
})
export class CarMarketplaceComponent implements OnInit, OnDestroy {
  @Input() showMarketplaces: boolean = true;
  @Input() useMarketplaceId: boolean = false;
  @Output() onDataPopulated = new EventEmitter();

  carmarketplaceId: string = '';
  carMarketplaces: Marketplace[] = [];

  marketplaceId: string = '';
  marketplaces: Marketplace[] = [];

  sub!: Subscription;
  subMarketplaces!: Subscription;
  loading:boolean = false;

  constructor(public dialog: MatDialog, 
    private carMarketplaceService: CarMarketplaceService, 
    private partnersService: PartnersService, 
    private ownerService : OwnersService) { }

  ngOnInit(): void {
    this.getCarmarketplacesList();
  }

  onLoadError(error: EntityTrackerError): void {
    console.log(error);
    this.loading = false;
    this.openDialog('0', '0', error.friendlyMessage!);
  }

  openDialog(enterAnimationDuration: string, exitAnimationDuration: string, message: string): void {
    this.dialog.open(SimpleDialogComponent, {
      data: message
    });
  }

  assignMarketplace($event: string) {
    this.marketplaceId = $event;
    this.parentNewCriteriaEvent();
  }

  onChange($event: Event) {
    if (this.showMarketplaces) {
      this.getMarketplaces();
    }
    this.parentNewCriteriaEvent();
  }

  getCarmarketplacesList() {
    this.loading = true;
    setTimeout(() => {
      this.sub = this.carMarketplaceService.GetCarmarketplacesList().subscribe(
        {
          next: (data: Marketplace[] | EntityTrackerError) => 
          { 
            this.carMarketplaces = <Marketplace[]>data; 
            //Send event to the marketplace component to set the marketplace in the combo
          this.ownerService.onMarketplaceChanged('',[]);
            this.loading = false;
          },
          error: (error: EntityTrackerError) => this.onLoadError(error)
        });
    }, 1000);
  }

  getMarketplaces() {
    let type = this.carmarketplaceId.split("$")[1];

    this.subMarketplaces = this.carMarketplaceService.MapCombo(type).subscribe({
      next: (response) => {
        this.marketplaces = <Marketplace[]>response;
         //Send event to the country component to set the country in the combo
         this.ownerService.onMarketplaceChanged('',this.marketplaces);
      },
      error: (error: EntityTrackerError) => this.onLoadError(error)
    })

  }

  parentNewCriteriaEvent() {
    this.onDataPopulated.next({ carmarketplaceId: this.carmarketplaceId, marketplaceId: this.marketplaceId });
  }

  ngOnDestroy(): void {
    if (this.sub!=undefined)
      this.sub.unsubscribe();
    if(this.subMarketplaces)    
      this.subMarketplaces.unsubscribe();    
  }
}


Estos son los tipos a los que hace referencia:

export class Owner {
    constructor(name: string, code: string) {
        this.name = name;
        this.code = code;
    }
    name: string = '';
    code: string = '';
}
export class Country {
    name: string = '';
    code: string = '';
    owner: string = '';
    constructor(owner: string, name: string, code: string) {
        this.owner = owner;
        this.name = name;
        this.code = code;
    }
}
export class Marketplace {
    value(value: any) {
        throw new Error('Method not implemented.');
    }
    constructor(owner: string, name: string, code: string) {
        this.owner = owner;
        this.name = name;
        this.code = code;
    }
    name: string = '';
    code: string = '';
    owner: string = '';
}
export class OwnerQueryProcessed
{
    constructor(moreThan1Owner:boolean,
        moreThan1Country:boolean,
        isAdmin:boolean)
        {            
            this.moreThan1Owner = moreThan1Owner;
            this.moreThan1Country = moreThan1Country;
            this.isAdmin = isAdmin;
        }        
        moreThan1Owner: boolean = false;
        moreThan1Country: boolean = false;
        isAdmin: boolean = false;
        public get executeQuery(): boolean {
            return (!this.moreThan1Country && !this.moreThan1Owner) || this.isAdmin;
        }
    
}

Y ya tengo estos datos preparados para los tests:

    let OWNERS: Owner[] = []
    let COUNTRIES: Country[] = [];
    let MARKETPLACES: Marketplace[] = []

        OWNERS = [
            new Owner('SPAIN', 'ES'),
            new Owner('FRANCE', 'FR'),
            new Owner('GERMANY', 'DE')
        ]
        MARKETPLACES = [
            new Marketplace('ES', 'SPAIN MK', 'ES'),
            new Marketplace('ES', 'FRANCE MK', 'FR'),
            new Marketplace('ES', 'GERMANY MK', 'DE')
        ]
        COUNTRIES = [
            new Country('SPAIN C', 'ES', 'ES'),
            new Country('FRANCE C', 'ES', 'FR'),
            new Country('GERMANY C', 'ES', 'DE')
        ]