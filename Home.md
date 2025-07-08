De este componente:

import { Component, EventEmitter, Input, OnChanges, OnInit, Output, SimpleChanges } from '@angular/core';
import { Marketplace } from '../owner';
import { ActivatedRoute } from '@angular/router';
import { OwnersService } from '../owners.service';
import { animateChild, query, style, transition, trigger, useAnimation } from '@angular/animations';
import { transitionAnimationOut } from '../animations';

@Component({
  selector: 'pm-marketplaces',
  templateUrl: './marketplaces.component.html',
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
export class MarketplacesComponent implements OnInit, OnChanges {
  @Input() showFirstLabelMarketplace:boolean=true;
  @Input() firstLabelMarketplace: string = "ALL";
  @Input() loading: boolean = false;
  @Output() onMarketplaceAssigned = new EventEmitter();

  marketplaces: Marketplace[] = [];
  marketplaceId: string = "";
  constructor(private route:ActivatedRoute, private ownersService:OwnersService) { }

  
  ngOnInit(): void {
    if(this.ownersService.marketplaceChangedAction$)
    {
      this.ownersService.marketplaceChangedAction$.subscribe((data) => 
      {
        this.marketplaces = data.marketplaces;
        this.marketplaceId = data.id;
        this.onMarketplaceAssigned.next(this.marketplaceId);
      });
    }
  }
  //When the combo is changed
  onChange($event: Event) {
    //method prevents propagation of the same event from being called.
    $event.stopPropagation();
    this.onMarketplaceAssigned.next(this.marketplaceId);
  }
  //When the input values change
  ngOnChanges(changes: SimpleChanges): void {
    this.onMarketplaceAssigned.next(this.marketplaceId);
  }

}

Sólo necesito testear el código que está en 

this.ownersService.marketplaceChangedAction$.subscribe((data) => 