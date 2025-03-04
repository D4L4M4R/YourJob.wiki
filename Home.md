y para estos?

    SharedModule,
    MatTableModule,
    MatTabsModule,
    MatPaginatorModule,
    MatDatepickerModule,
    MatIconModule,
    MatSortModule,
    MatExpansionModule,

en este modulo:

import { RouterModule } from "@angular/router";
import { ConvertToSpacesPipe } from "../core/convert-to-spaces.pipe";
import { CommonModule } from "@angular/common";
import { NgModule } from "@angular/core";
import { ReactiveFormsModule, FormsModule } from "@angular/forms";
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
import { OwnersComponent } from "./owners.component";
import { OwnersModule } from "./owners.module";
import { OwnerListComponent } from "./owner-list.component";

@NgModule({
  declarations: [
    OwnerListComponent,
    OwnerDetailComponent,
    OwnersComponent,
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
