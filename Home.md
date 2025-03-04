Tengo esto copiado de otro proyecto que funciona:

import { CommonModule } from "@angular/common";
import { NgModule } from "@angular/core";
import { FormsModule, ReactiveFormsModule } from "@angular/forms";
import { OwnersModule } from "./owners.module";
import { ParseJsonPipe } from "./parse-json.pipe";
import { EntityTypeNamePipe } from "./entity-type-name.pipe";
import { ArrayOrderByPipe } from "./order-by.pipe";
import { MatSortModule } from "@angular/material/sort";
import { MatTooltipModule } from "@angular/material/tooltip";
import { MatListModule } from "@angular/material/list";
import { MatIconModule } from "@angular/material/icon";

@NgModule({    
  imports: [
    CommonModule,
    FormsModule,
    OwnersModule,
    FormsModule,
    ReactiveFormsModule,
    MatSortModule,
    MatTooltipModule,
    MatListModule,
    MatIconModule,
  ],
  exports: [
    CommonModule,
    FormsModule,
    OwnersModule,
    MatSortModule,
    EntityTypeNamePipe,
    ParseJsonPipe,
    ArrayOrderByPipe,
  ],
  declarations:[
    ParseJsonPipe, 
    EntityTypeNamePipe,
    ArrayOrderByPipe,
  ]
})
export class SharedModule { }


import { CommonModule } from '@angular/common';
import { OwnersComponent } from '../owners/owners.component';
import { LoadingSpinnerComponent } from './loading-spinner/loading-spinner.component';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { NgModule } from '@angular/core';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatSelectModule } from '@angular/material/select';
import { MatInputModule } from '@angular/material/input';
import { MatCheckboxModule } from '@angular/material/checkbox';
import { MatAutocompleteModule } from '@angular/material/autocomplete';

@NgModule({
  declarations: [
    //OwnersComponent,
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
    //OwnersComponent,
    LoadingSpinnerComponent,
  ]
})
export class OwnersModule { }



import {Component, Input} from '@angular/core'
import { animateChild, query, style, transition, trigger, useAnimation } from '@angular/animations';
import { transitionAnimationIn, transitionAnimationOut } from '../../owners/animations';

@Component({
  selector: 'wb-loading-spinner',
  templateUrl: './loading-spinner.component.html',
  animations: [
    trigger('ngIfAnimation', [
      transition(':enter, :leave', [
        query('@*', animateChild())
      ])
    ]),
    trigger('easeInOut', [
      transition('void => *', [
        useAnimation(transitionAnimationIn, {
          params: {
            opacitystart : 0,
            opacityend : 1
          }
        })         
      ]),
      transition('* => void', [
        useAnimation(transitionAnimationOut, {
          params: {
            opacitystart : 1,
            opacityend : 0
          }
        })   
      ])
    ])
  ]
})
export class LoadingSpinnerComponent {
  @Input() loading:boolean = false;
}



import { NgModule } from "@angular/core";
import { CommonModule } from "@angular/common";
import { RouterModule } from "@angular/router";
import { ReactiveFormsModule, FormsModule } from "@angular/forms";

import { MatTableModule } from "@angular/material/table";
import { MatTabsModule } from "@angular/material/tabs";
import { MatPaginatorModule } from "@angular/material/paginator";
import { MatDatepickerModule } from "@angular/material/datepicker";
import { MatIconModule } from "@angular/material/icon";
import { MatSortModule } from "@angular/material/sort";
import { MatExpansionModule } from "@angular/material/expansion";
import { MatAutocompleteModule } from "@angular/material/autocomplete";
import { MatChipsModule } from "@angular/material/chips";
import { MatNativeDateModule } from "@angular/material/core";
import { MatDialogModule } from "@angular/material/dialog";
import { MatFormFieldModule } from "@angular/material/form-field";
import { MatInputModule } from "@angular/material/input";
import { MatSelectModule } from "@angular/material/select";

import { OwnerDetailComponent } from "./owner-detail.component";
import { OwnerGuard } from "./owner.guard";
import { OwnersResolver } from "./owners-resolver.service";
//import { OwnersComponent } from "./owners.component";
import { OwnersModule } from "../shared/owners.module";
import { OwnerListComponent } from "./owner-list.component";
import { ConvertToSpacesPipe } from "../core/convert-to-spaces.pipe";
import { SharedModule } from "../shared/shared.module";

@NgModule({
  declarations: [
    OwnerListComponent,
    OwnerDetailComponent,
    //OwnersComponent,
    ConvertToSpacesPipe,
    ],
  imports: [
    SharedModule,
    MatTableModule,
    MatTabsModule,
    MatPaginatorModule,
    MatDatepickerModule,
    MatIconModule,
    MatSortModule,
    MatExpansionModule,
    CommonModule,  
    ReactiveFormsModule,
    MatSelectModule,
    MatNativeDateModule,
    FormsModule,
    MatInputModule,
    MatAutocompleteModule,
    MatFormFieldModule,
    MatDialogModule,
    MatChipsModule,
    OwnersModule,
    RouterModule.forChild([
      {
        path: '',
        component: OwnerListComponent  
      },       
      { 
        path: ':code',
        canActivate: [OwnerGuard],
        component: OwnerDetailComponent,
        resolve: {ownerDataResolver : OwnersResolver},
        // children: [
        //   { 
        //     path: '', 
        //     redirectTo: 'countryDelegations',
        //     pathMatch: 'full' 
        //   },
        //   { 
        //     path: 'countryDelegations', 
        //     component: CountryDelegationComponent 
        //   },
        // ]
      }, 
    ])    
  ]
})
export class OwnerModule { }









Al compilar tengo estos errores:

Application bundle generation failed. [1.904 seconds]

X [ERROR] TS-996007: The Component 'OwnersComponent' is declared by more than one NgModule. [plugin angular-compiler]

    src/app/owners/owners.component.ts:18:13:
      18 │ export class OwnersComponent extends ComponentBase implements OnIn...
         ╵              ~~~~~~~~~~~~~~~

  'OwnersComponent' is listed in the declarations of the NgModule 'OwnersModule'.

    src/app/shared/owners.module.ts:14:4:
      14 │     OwnersComponent,
         ╵     ~~~~~~~~~~~~~~~

  'OwnersComponent' is listed in the declarations of the NgModule 'OwnerModule'.

    src/app/owners/owner.module.ts:34:4:
      34 │     OwnersComponent,
         ╵     ~~~~~~~~~~~~~~~


X [ERROR] TS-996008: Component LoadingSpinnerComponent is standalone, and cannot be declared in an NgModule. Did you mean to import it instead? [plugin angular-compiler]

    src/app/shared/owners.module.ts:15:4:
      15 │     LoadingSpinnerComponent,
         ╵     ~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] TS-996004: Can't be exported from this NgModule, as it must be imported first [plugin angular-compiler]

    src/app/shared/owners.module.ts:30:4:
      30 │     LoadingSpinnerComponent,
         ╵     ~~~~~~~~~~~~~~~~~~~~~~~
