Vale el componente Restrictions se ve así:

import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { FormGroup } from '@angular/forms';

@Component({
  selector: 'pm-restrictions',
  templateUrl: './restrictions.component.html',
})
export class RestrictionsComponent implements OnInit {
  @Input() i: number = 0;
  @Input() formGroup!: FormGroup;
  @Output() onRestrictionDeleted = new EventEmitter();

  constructor() { }

  ngOnInit(): void {
  }

  removeRestriction(index:number):void
  {
    this.onRestrictionDeleted.next(index);
  }
}


<div [formGroup]="formGroup">
    <dl class="row">
        <dt class="col-sm-1 text-right">
            <label attr.for="{{'name' + i }}">Name</label>
        </dt>
        <dd class="col-sm-6">
            <input id="{{'name'+ i }}"
                   class="form-control"
                   formControlName="name" />
        </dd>
        <dt class="col-sm-2 text-right">
            <label attr.for="{{'required' + i }}">Required</label>
        </dt>
        <dd class="col-sm-1">
            <div class="checkbox">
                <label>
                    <input type="checkbox"
                           formControlName="required"
                           id="{{'required' + i }}" />
                </label>
            </div>
        </dd>
        <dd class="col-sm-1 text-right">
            <a id="btnRemove"
               class="btn btn-toolbar"
               (click)="removeRestriction(i)"><span class="bi bi-x"></span></a>
        </dd>
    </dl>
 </div>


Pero necesito que el campo name, en vez de un input, sea un select con el código y descripción del enumerado EnumRestrictions 

Donde:

export enum EnumRestrictions {
  Title = 1,
  NumberOfDoors = 2
}