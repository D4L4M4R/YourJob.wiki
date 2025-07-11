Ahora este:

import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { FormGroup } from '@angular/forms';

@Component({
  selector: 'pm-language-resource',
  templateUrl: './language.component.html'
})
export class LanguageResourceComponent implements OnInit {
  @Input() i:number = 0;
  @Input() formGroup!: FormGroup;
  @Output() onLanguageDeleted = new EventEmitter();
  constructor() { }

  ngOnInit(): void {
  }
  removeLanguage(index:number):void
  {
    this.onLanguageDeleted.next(index);
  }

}
