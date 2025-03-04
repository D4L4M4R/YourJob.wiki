import { CommonModule } from '@angular/common';
import { NgModule } from '@angular/core';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { OwnersComponent } from '../owners/owners.component';
import { LoadingSpinnerComponent } from './loading-spinner/loading-spinner.component';

// 🚀 Importar módulos de Angular Material que faltan
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatSelectModule } from '@angular/material/select';
import { MatInputModule } from '@angular/material/input';
import { MatCheckboxModule } from '@angular/material/checkbox';
import { MatAutocompleteModule } from '@angular/material/autocomplete';
import { MatChipsModule } from '@angular/material/chips';
import { MatIconModule } from '@angular/material/icon';
import { MatButtonModule } from '@angular/material/button';

// 🚀 Importar RouterModule porque hay errores con `[routerLink]`
import { RouterModule } from '@angular/router';

@NgModule({
  declarations: [
    OwnersComponent,  // ✅ Se mantiene la declaración del componente aquí
  ],
  imports: [
    CommonModule,
    FormsModule,
    ReactiveFormsModule,
    RouterModule, // ✅ Se agrega porque `routerLink` no se reconoce
    MatFormFieldModule,
    MatSelectModule,
    MatInputModule,
    MatCheckboxModule,
    MatAutocompleteModule,
    MatChipsModule, // ✅ Faltaba para `mat-chip-grid` y `mat-chip-row`
    MatIconModule, // ✅ Faltaba para `<mat-icon>`
    MatButtonModule, // ✅ Faltaba para los botones
  ],
  exports: [
    OwnersComponent
  ]
})
export class OwnersModule { }
