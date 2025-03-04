import { CommonModule } from '@angular/common';
import { OwnersComponent } from './owners.component';
import { LoadingSpinnerComponent } from '../shared/loading-spinner/loading-spinner.component';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { NgModule } from '@angular/core';
import { MatFormFieldModule } from '@angular/material/form-field';

@NgModule({
  declarations: [
    OwnersComponent,
    LoadingSpinnerComponent,

  ],
  imports: [
    CommonModule,
    FormsModule,
    MatFormFieldModule,
    MatSelectModule,
    MatInputModule,
    MatCheckboxModule,
    MatAutocompleteModule, 
    ReactiveFormsModule
  ],
  exports: [
    OwnersComponent,
    LoadingSpinnerComponent,
  ]
})
export class OwnersModule { }
