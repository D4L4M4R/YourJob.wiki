import { Component, Inject } from '@angular/core';
import { MatDialogRef, MatDialogModule, MAT_DIALOG_DATA } from '@angular/material/dialog';
import { MatButtonModule } from '@angular/material/button';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'confirm-dialog-summary',
  templateUrl: 'confirm-dialog-summary.component.html',
  standalone: true,
  imports: [CommonModule, MatDialogModule, MatButtonModule],
})
export default class ConfirmDialogSummaryComponent {
  errors:string[] = ["Hola","hola2"];
  constructor(public dialogRef: MatDialogRef<ConfirmDialogSummaryComponent>,
    @Inject(MAT_DIALOG_DATA) public data: Summary) { 
    }
    getKeysDictionary(obj : {[key:string]:string[]}) : string[]{
      return Object.keys(obj);
    }
}
class Summary {
  constructor(public title: string, public errors: { [key: string]: string[]; }) {
  }
}

