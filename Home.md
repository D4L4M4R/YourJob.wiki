Y aquí:

import { CommonModule } from "@angular/common";
import { NgModule } from "@angular/core";
import { FormsModule, ReactiveFormsModule } from "@angular/forms";
import { OwnersModule } from "../owners/owners.module";
import { ParseJsonPipe } from "./parse-json.pipe";
import { EntityTypeNamePipe } from "./entity-type-name.pipe";
import { ArrayOrderByPipe } from "./order-by.pipe";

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


Me dan error estos:

MatSortModule,
    MatTooltipModule,
    MatListModule,
    MatIconModule,

MatSortModule,