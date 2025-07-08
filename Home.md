De este componente:

import { Component, EventEmitter, Input, OnChanges, OnDestroy, OnInit, Output, SimpleChanges } from '@angular/core';
import { Country } from '../owner';
import { OwnersService } from '../owners.service';
import { animateChild, query, style, transition, trigger, useAnimation } from '@angular/animations';
import { transitionAnimationOut } from '../animations';
import { Form, FormGroup, FormGroupDirective } from '@angular/forms';
import { Subscription } from 'rxjs';

@Component({
  selector: 'pm-countries',
  templateUrl: './countries.component.html',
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
export class CountriesComponent implements OnChanges, OnDestroy {
  @Input() loading: boolean = false;  
  @Input() countryRequired: boolean = false;
  @Input() form: FormGroup | undefined;
  @Input() submitted: boolean = false;
  @Input() showAll: boolean = true;
  @Output() onCountryAssigned = new EventEmitter<any>();
  @Output() onDataPopulated = new EventEmitter();

  countryId: string = "";
  countries: Country[] = [];
  sub: Subscription | undefined;
  constructor(private ownersService:OwnersService) {
    this.sub = this.ownersService.countryChangedAction$.subscribe((data) => 
      {
        if(data)
        {
          this.countryId = data.id;
          this.countries = data.countries;
          if(this.onCountryAssigned)
          {
            this.onCountryAssigned.next(this.countryId);
          }
        }
      });
   }
  ngOnDestroy(): void {
    if(this.sub)
      this.sub.unsubscribe();
  }
  onChange($event: Event) {
    this.parentNewCriteriaEvent();
    this.onCountryAssigned.next(this.countryId);
  }
  ngOnChanges(changes: SimpleChanges): void {
    this.onCountryAssigned.next(this.countryId);
  }
  parentNewCriteriaEvent() {
    this.onDataPopulated.next({ countryId: this.countryId });
  }
}


Sólo necesito testear el if que está en el subscribe del constructor