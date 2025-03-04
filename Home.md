En este módulo:

import { CommonModule } from '@angular/common';
import { OwnersComponent } from './owners.component';
import { LoadingSpinnerComponent } from '../shared/loading-spinner/loading-spinner.component';
import { FormsModule } from '@angular/forms';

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

Tengo estos errores:

Cannot find name 'MatFormFieldModule'.ts(2304)
Cannot find name 'MatSelectModule'.ts(2304)
Cannot find name 'MatInputModule'.ts(2304)
Cannot find name 'MatCheckboxModule'.ts(2304)
Cannot find name 'MatAutocompleteModule'.ts(2304)
Cannot find name 'ReactiveFormsModule'.ts(2304)
