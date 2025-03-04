import { NgModule } from "@angular/core";
import { CommonModule } from "@angular/common";
import { RouterModule } from "@angular/router";
import { ReactiveFormsModule, FormsModule } from "@angular/forms";

// Importar Angular Material correctamente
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

// Importaciones de los componentes y servicios
import { OwnerDetailComponent } from "./owner-detail.component";
import { OwnerGuard } from "./owner.guard";
import { OwnersResolver } from "./owners-resolver.service";
import { OwnersComponent } from "./owners.component";
import { OwnersModule } from "./owners.module";
import { OwnerListComponent } from "./owner-list.component";
import { ConvertToSpacesPipe } from "../core/convert-to-spaces.pipe";