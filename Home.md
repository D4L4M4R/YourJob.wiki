import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { FormGroup } from '@angular/forms';
import { EnumRestrictions } from '../marketpalce-delegation'; // Ajusta la ruta si es distinta

@Component({
  selector: 'pm-restrictions',
  templateUrl: './restrictions.component.html',
})
export class RestrictionsComponent implements OnInit {
  @Input() i: number = 0;
  @Input() formGroup!: FormGroup;
  @Output() onRestrictionDeleted = new EventEmitter();

  restrictionsOptions: { key: string, value: number }[] = [];

  constructor() { }

  ngOnInit(): void {
    this.restrictionsOptions = Object.keys(EnumRestrictions)
      .filter(key => isNaN(Number(key))) // Solo las claves
      .map(key => ({ key: key, value: EnumRestrictions[key as keyof typeof EnumRestrictions] }));
  }

  removeRestriction(index: number): void {
    this.onRestrictionDeleted.next(index);
  }
}
