Vamos con este componente:

import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { FormGroup } from '@angular/forms';
import { COMMA, ENTER } from '@angular/cdk/keycodes';
import { Chips } from '../special-offers-wizard';
import { MatChipInputEvent} from '@angular/material/chips';

@Component({
  selector: 'pm-special-offer',
  templateUrl: './special-offer.component.html'
})
export class SpecialOfferComponent implements OnInit {

  @Input() i:number = 0;
  @Input() formGroup!: FormGroup;
  @Input() chips: Chips | undefined;
  @Output() onActionInOffer = new EventEmitter();
  readonly separatorKeysCodes: number[] = [ENTER, COMMA];
  
  constructor() { }

  ngOnInit(): void {
  }
  
  removeModel(value: string,index: number) {
    this.onActionInOffer.next({index: index, type:'model', action:'remove',value: value});
  }
  addModel($event: MatChipInputEvent,index: number) {
    this.onActionInOffer.next({index: index, type:'model', action:'add', chipEvent:$event});
  }
  removeFuel(value: string,index: number) {
    this.onActionInOffer.next({index: index, type:'fuel', action:'remove', value: value});
  }
  addText(index: number) {
    this.onActionInOffer.next({index: index, type:'text', action:'add'});
  }
  removeOffer(index: number) {
    this.onActionInOffer.next({index: index, type:'offer', action:'remove'});
  }
  addLocation($event: MatChipInputEvent,index: number) {
    this.onActionInOffer.next({index: index, type:'location', action:'add',chipEvent:$event});
  }
  addFuel($event: MatChipInputEvent,index: number) {
    this.onActionInOffer.next({index: index, type:'fuel', action:'add',chipEvent:$event});
  }
  removeLocation(value: string,index: number) {
    this.onActionInOffer.next({index: index, type:'location', action:'remove',value: value});
  }

}
