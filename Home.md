Application bundle generation failed. [0.959 seconds]

X [ERROR] Could not resolve "../shared/simple-dialog/simple-dialog.component"

    src/app/core/componentBase.ts:1:38:
      1 │ ...Component } from "../shared/simple-dialog/simple-dialog.component";
        ╵                     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] TS2307: Cannot find module '../shared/simple-dialog/simple-dialog.component' or its corresponding type declarations. [plugin angular-compiler]

    src/app/core/componentBase.ts:3:38:
      3 │ ...Component } from "../shared/simple-dialog/simple-dialog.component";
        ╵                     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] TS2307: Cannot find module '../shared/simple-dialog/simple-dialog.component' or its corresponding type declarations. [plugin angular-compiler]

    src/app/owners/owner-detail.component.ts:5:38:
      5 │ ...Component } from '../shared/simple-dialog/simple-dialog.component';
        ╵                     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] TS2307: Cannot find module 'src/app/core/componentBase' or its corresponding type declarations. [plugin angular-compiler]

    src/app/owners/owner-detail.component.ts:9:30:
      9 │ import { ComponentBase } from "src/app/core/componentBase";
        ╵                               ~~~~~~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] TS2339: Property 'openDialog' does not exist on type 'OwnerDetailComponent'. [plugin angular-compiler]

    src/app/owners/owner-detail.component.ts:40:15:
      40 │           this.openDialog(ownerResolved.error);
         ╵                ~~~~~~~~~~


X [ERROR] TS2339: Property 'onSaveError' does not exist on type 'OwnerDetailComponent'. [plugin angular-compiler]

    src/app/owners/owner-detail.component.ts:71:56:
      71 │ ...ror: err => (error: EntityTrackerError) => this.onSaveError(error)
         ╵                                                    ~~~~~~~~~~~


X [ERROR] TS2307: Cannot find module '../shared/simple-dialog/simple-dialog.component' or its corresponding type declarations. [plugin angular-compiler]

    src/app/owners/owner-list.component.ts:5:38:
      5 │ ...Component } from "../shared/simple-dialog/simple-dialog.component";
        ╵                     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] TS-996008: Component OwnerListComponent is standalone, and cannot be declared in an NgModule. Did you mean to import it instead? [plugin angular-compiler]

    src/app/owners/owner.module.ts:32:4:
      32 │     OwnerListComponent,
         ╵     ~~~~~~~~~~~~~~~~~~


X [ERROR] TS-996008: Component OwnerDetailComponent is standalone, and cannot be declared in an NgModule. Did you mean to import it instead? [plugin angular-compiler]

    src/app/owners/owner.module.ts:33:4:
      33 │     OwnerDetailComponent,
         ╵     ~~~~~~~~~~~~~~~~~~~~


X [ERROR] TS-996008: Component OwnersComponent is standalone, and cannot be declared in an NgModule. Did you mean to import it instead? [plugin angular-compiler]

    src/app/owners/owner.module.ts:34:4:
      34 │     OwnersComponent,
         ╵     ~~~~~~~~~~~~~~~


X [ERROR] TS-996008: Pipe ConvertToSpacesPipe is standalone, and cannot be declared in an NgModule. Did you mean to import it instead? [plugin angular-compiler]

    src/app/owners/owner.module.ts:35:4:
      35 │     ConvertToSpacesPipe,
         ╵     ~~~~~~~~~~~~~~~~~~~


X [ERROR] TS-996002: This import contains errors, which may affect components that depend on this NgModule. [plugin angular-compiler]

    src/app/owners/owner.module.ts:38:4:
      38 │     SharedModule,
         ╵     ~~~~~~~~~~~~


X [ERROR] TS-996002: This import contains errors, which may affect components that depend on this NgModule. [plugin angular-compiler]

    src/app/owners/owner.module.ts:56:4:
      56 │     OwnersModule,
         ╵     ~~~~~~~~~~~~


X [ERROR] TS-996007: The Component 'OwnersComponent' is declared by more than one NgModule. [plugin angular-compiler]

    src/app/owners/owners.component.ts:17:13:
      17 │ export class OwnersComponent extends ComponentBase implements OnIn...
         ╵              ~~~~~~~~~~~~~~~

  'OwnersComponent' is listed in the declarations of the NgModule 'OwnersModule'.

    src/app/owners/owners.module.ts:14:4:
      14 │     OwnersComponent,
         ╵     ~~~~~~~~~~~~~~~

  'OwnersComponent' is listed in the declarations of the NgModule 'OwnerModule'.

    src/app/owners/owner.module.ts:34:4:
      34 │     OwnersComponent,
         ╵     ~~~~~~~~~~~~~~~


X [ERROR] TS-996008: Component OwnersComponent is standalone, and cannot be declared in an NgModule. Did you mean to import it instead? [plugin angular-compiler]

    src/app/owners/owners.module.ts:14:4:
      14 │     OwnersComponent,
         ╵     ~~~~~~~~~~~~~~~


X [ERROR] TS-996008: Component LoadingSpinnerComponent is standalone, and cannot be declared in an NgModule. Did you mean to import it instead? [plugin angular-compiler]

    src/app/owners/owners.module.ts:15:4:
      15 │     LoadingSpinnerComponent,
         ╵     ~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] TS-996004: Can't be exported from this NgModule, as it must be imported first [plugin angular-compiler]

    src/app/owners/owners.module.ts:29:4:
      29 │     OwnersComponent,
         ╵     ~~~~~~~~~~~~~~~


X [ERROR] TS-996004: Can't be exported from this NgModule, as it must be imported first [plugin angular-compiler]

    src/app/owners/owners.module.ts:30:4:
      30 │     LoadingSpinnerComponent,
         ╵     ~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] TS-996002: This import contains errors, which may affect components that depend on this NgModule. [plugin angular-compiler]

    src/app/shared/shared.module.ts:17:4:
      17 │     OwnersModule,
         ╵     ~~~~~~~~~~~~


X [ERROR] TS-996003: This export contains errors, which may affect components that depend on this NgModule. [plugin angular-compiler]

    src/app/shared/shared.module.ts:28:4:
      28 │     OwnersModule,
         ╵     ~~~~~~~~~~~~


X [ERROR] TS-996004: Can't be exported from this NgModule, as it must be imported first [plugin angular-compiler]

    src/app/shared/shared.module.ts:30:4:
      30 │     EntityTypeNamePipe,
         ╵     ~~~~~~~~~~~~~~~~~~


X [ERROR] TS-996004: Can't be exported from this NgModule, as it must be imported first [plugin angular-compiler]

    src/app/shared/shared.module.ts:31:4:
      31 │     ParseJsonPipe,
         ╵     ~~~~~~~~~~~~~


X [ERROR] TS-996004: Can't be exported from this NgModule, as it must be imported first [plugin angular-compiler]

    src/app/shared/shared.module.ts:32:4:
      32 │     ArrayOrderByPipe,
         ╵     ~~~~~~~~~~~~~~~~


X [ERROR] TS-996008: Pipe ParseJsonPipe is standalone, and cannot be declared in an NgModule. Did you mean to import it instead? [plugin angular-compiler]

    src/app/shared/shared.module.ts:35:4:
      35 │     ParseJsonPipe,
         ╵     ~~~~~~~~~~~~~


X [ERROR] TS-996008: Pipe EntityTypeNamePipe is standalone, and cannot be declared in an NgModule. Did you mean to import it instead? [plugin angular-compiler]

    src/app/shared/shared.module.ts:36:4:
      36 │     EntityTypeNamePipe,
         ╵     ~~~~~~~~~~~~~~~~~~


X [ERROR] TS-996008: Pipe ArrayOrderByPipe is standalone, and cannot be declared in an NgModule. Did you mean to import it instead? [plugin angular-compiler]

    src/app/shared/shared.module.ts:37:4:
      37 │     ArrayOrderByPipe,
         ╵     ~~~~~~~~~~~~~~~~