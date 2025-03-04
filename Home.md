PS C:\Projects\BFF\POC-OmegaConsole\BffOmegaClient> npm start

> bff-omega-client@0.0.0 start
> ng serve

Component HMR has been enabled.
If you encounter application reload issues, you can manually reload the page to bypass HMR and/or disable this feature with the `--no-hmr` command line option.
Please consider reporting any issues you encounter here: https://github.com/angular/angular-cli/issues

Application bundle generation failed. [9.695 seconds]

X [ERROR] NG8001: 'mat-chip-grid' is not a known element:
1. If 'mat-chip-grid' is an Angular component, then verify that it is part of this module.
2. If 'mat-chip-grid' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message. [plugin angular-compiler]

    src/app/owners/owners.component.html:106:20:
      106 │                     <mat-chip-grid #chipListModel>
          ╵                     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

  Error occurs in the template of component OwnersComponent.

    src/app/owners/owners.component.ts:15:15:
      15 │   templateUrl: './owners.component.html',
         ╵                ~~~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] NG8001: 'mat-chip-row' is not a known element:
1. If 'mat-chip-row' is an Angular component, then verify that it is part of this module.
2. If 'mat-chip-row' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message. [plugin angular-compiler]

    src/app/owners/owners.component.html:107:24:
      107 │ ...          <mat-chip-row *ngFor="let ca of customAttributesKeys...
          ╵              ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

  Error occurs in the template of component OwnersComponent.

    src/app/owners/owners.component.ts:15:15:
      15 │   templateUrl: './owners.component.html',
         ╵                ~~~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] NG8002: Can't bind to 'editable' since it isn't a known property of 'mat-chip-row'.
1. If 'mat-chip-row' is an Angular component and it has 'editable' input, then verify that it is part of this module.
2. If 'mat-chip-row' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message.
3. To allow any property add 'NO_ERRORS_SCHEMA' to the '@NgModule.schemas' of this component. [plugin angular-compiler]

    src/app/owners/owners.component.html:108:32:
      108 │                                 [editable]="true"
          ╵                                 ~~~~~~~~~~~~~~~~~

  Error occurs in the template of component OwnersComponent.

    src/app/owners/owners.component.ts:15:15:
      15 │   templateUrl: './owners.component.html',
         ╵                ~~~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] NG8002: Can't bind to 'removable' since it isn't a known property of 'mat-chip-row'.
1. If 'mat-chip-row' is an Angular component and it has 'removable' input, then verify that it is part of this module.
2. If 'mat-chip-row' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message.
3. To allow any property add 'NO_ERRORS_SCHEMA' to the '@NgModule.schemas' of this component. [plugin angular-compiler]

    src/app/owners/owners.component.html:109:32:
      109 │                                 [removable]="true"
          ╵                                 ~~~~~~~~~~~~~~~~~~

  Error occurs in the template of component OwnersComponent.

    src/app/owners/owners.component.ts:15:15:
      15 │   templateUrl: './owners.component.html',
         ╵                ~~~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] NG8001: 'mat-icon' is not a known element:
1. If 'mat-icon' is an Angular component, then verify that it is part of this module.
2. If 'mat-icon' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message. [plugin angular-compiler]

    src/app/owners/owners.component.html:113:32:
      113 │                                 <mat-icon>cancel</mat-icon>
          ╵                                 ~~~~~~~~~~

  Error occurs in the template of component OwnersComponent.

    src/app/owners/owners.component.ts:15:15:
      15 │   templateUrl: './owners.component.html',
         ╵                ~~~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] NG8002: Can't bind to 'matChipInputFor' since it isn't a known property of 'input'. [plugin angular-compiler]

    src/app/owners/owners.component.html:116:31:
      116 │ ...        <input [matChipInputFor]="chipListModel" placeholder="...
          ╵                   ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

  Error occurs in the template of component OwnersComponent.

    src/app/owners/owners.component.ts:15:15:
      15 │   templateUrl: './owners.component.html',
         ╵                ~~~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] NG8002: Can't bind to 'matChipInputSeparatorKeyCodes' since it isn't a known property of 'input'. [plugin angular-compiler]

    src/app/owners/owners.component.html:117:28:
      117 │ ...             [matChipInputSeparatorKeyCodes]="separatorKeysCodes"
          ╵                 ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

  Error occurs in the template of component OwnersComponent.

    src/app/owners/owners.component.ts:15:15:
      15 │   templateUrl: './owners.component.html',
         ╵                ~~~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] NG8002: Can't bind to 'matChipInputAddOnBlur' since it isn't a known property of 'input'. [plugin angular-compiler]

    src/app/owners/owners.component.html:118:28:
      118 │                             [matChipInputAddOnBlur]="true"
          ╵                             ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

  Error occurs in the template of component OwnersComponent.

    src/app/owners/owners.component.ts:15:15:
      15 │   templateUrl: './owners.component.html',
         ╵                ~~~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] NG5: Argument of type 'Event' is not assignable to parameter of type 'MatChipInputEvent'.
  Type 'Event' is missing the following properties from type 'MatChipInputEvent': input, value, chipInput [plugin angular-compiler]

    src/app/owners/owners.component.html:119:60:
      119 │ ...                        (matChipInputTokenEnd)="onAddCA($event)">
          ╵                                                            ~~~~~~

  Error occurs in the template of component OwnersComponent.

    src/app/owners/owners.component.ts:15:15:
      15 │   templateUrl: './owners.component.html',
         ╵                ~~~~~~~~~~~~~~~~~~~~~~~~~


X [ERROR] NG8002: Can't bind to 'routerLink' since it isn't a known property of 'a'. [plugin angular-compiler]

    src/app/owners/owners.component.html:128:44:
      128 │ ...                  value="Save" /> | <a [routerLink]="['/owners']"
          ╵                                           ~~~~~~~~~~~~~~~~~~~~~~~~~~

  Error occurs in the template of component OwnersComponent.

    src/app/owners/owners.component.ts:15:15:
      15 │   templateUrl: './owners.component.html',
         ╵                ~~~~~~~~~~~~~~~~~~~~~~~~~
