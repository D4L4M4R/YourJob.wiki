Ahora este:

import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { FormGroup } from '@angular/forms';
import { PartnersService } from '../../partners.service';

@Component({
  selector: 'pm-settings',
  templateUrl: './settings.component.html'
})
export class SettingsComponent implements OnInit {
  @Input() i:number = 0;
  @Input() formGroup!: FormGroup;
  @Output() onSettingDeleted = new EventEmitter();
  constructor() { }

  ngOnInit(): void {
  }
  removeSetting(index:number):void
  {
    this.onSettingDeleted.next(index);
  }

}
