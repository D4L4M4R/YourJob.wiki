Tengo este componente:

import { Component, Inject, Input } from '@angular/core';
import { MatDialogRef, MatDialogModule, MAT_DIALOG_DATA } from '@angular/material/dialog';
import { MatButtonModule } from '@angular/material/button';

@Component({
  selector: 'confirm-dialog-simply',
  templateUrl: 'confirm-dialog-simply.component.html',
  standalone: true,
  imports: [MatDialogModule, MatButtonModule],
})
export class ConfirmDialogSimplyComponent {

  @Input() textButtonAccept: string = "Lost the changes";

  constructor(public dialogRef: MatDialogRef<ConfirmDialogSimplyComponent>,
    @Inject(MAT_DIALOG_DATA) public data: any) {
    if (data.textButtonAccept)
      this.textButtonAccept = data.textButtonAccept;
  }


  onNoClick(): void {
    this.dialogRef.close(false);
  }
  onYesClick(): void {
    this.dialogRef.close(true);
  }
}

 y necesito testear lo métodos onNoClick y onYesClick