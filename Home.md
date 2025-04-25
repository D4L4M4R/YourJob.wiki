Teniendo en cuenta que las especificaciones han cambiado y que ahora lo que recibo y envío a la API tiene este formato:

export class Restriction {
  constructor(
    public code: number | undefined,
    public name: string,
    public required: boolean,
    public customAttributes: string[] | undefined
  ) { }
}

Me ayudas a adaptar el código?

MarketplaceDelegationsComponent:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Subscription } from 'rxjs';
import { MatDialog } from '@angular/material/dialog';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { ActivatedRoute, Router } from '@angular/router';
import { EnumRestrictions, MarketplaceDelegation, Restriction } from '../marketpalce-delegation';
import { MarketplaceDelegationService } from '../marketplaceDelegation.service';
import { ComponentBase } from "src/app/core/componentBase";
import { uniqueRestrictionNamesValidator } from './unique-restriction-names-validator';

@Component({
  selector: 'pm-marketplaceDelegations',
  templateUrl: './marketplaceDelegations.component.html'
})
export class MarketplaceDelegationsComponent extends ComponentBase implements OnInit, OnDestroy {
  pageTitle: string = 'Marketplace Delegation Management';
  marketplaceDelegation: MarketplaceDelegation | undefined;
  private sub: Subscription | undefined;
  marketplaceDelegationForm!: FormGroup;
  errorMessage: any;
  create: boolean = false;

  selectedCarMarketplaceId: string = '';
  selectedMarketplaceId: string = '';
  saveSub: Subscription | undefined;
  updateSub: Subscription | undefined;
  getSub: Subscription | undefined;

  restrictions = Object.keys(EnumRestrictions).filter(key => isNaN(+key));

  constructor(dialog: MatDialog, private fb: FormBuilder, private marketplaceDelegationService: MarketplaceDelegationService,
    private route: ActivatedRoute, private router: Router) { super(dialog); }

  ngOnInit(): void {
    this.initReactiveForm();
    this.sub = this.route.paramMap.subscribe(
      params => {
        const id = params.get('id');
        const mkId = params.get('mkId');
        this.getMarketplaceDelegation(id!, mkId!);
      }
    );
  }

  ngOnDestroy(): void {
    if (this.sub != undefined)
      this.sub.unsubscribe();
    if (this.updateSub != undefined)
      this.updateSub.unsubscribe();
    if (this.saveSub != undefined)
      this.saveSub.unsubscribe();
    if (this.getSub != undefined)
      this.getSub.unsubscribe();
  }

  initReactiveForm() {
    this.marketplaceDelegationForm = this.fb.group(
      {
        Id: '',
        ApiUrl: ['', [Validators.required]],
        Name: ['', [Validators.required]],
        RecomendedBrowseNodes: ['', [Validators.required]],
        CarMarketplaceId: '',
        CarMarketplaceName: '',
        MarketplaceId: '',
        MarketplaceType: '',
        LogoUrl: ['', [Validators.required]],
        restrictions: this.fb.array([], [uniqueRestrictionNamesValidator]),
      }
    )
  }

  buildRestriction(code: number | undefined = undefined, name: string = '', required: boolean = false, customAttributes: string = ""): FormGroup {
    return this.fb.group({
      code: [code],
      name: [name, Validators.required],
      required,
      customAttributes,
    });
  }

  addRestriction(): void {
    const newControl = this.buildRestriction();

    const existingIndex = this.marketplaceRestrictions.controls.findIndex(ctrl => 
      ctrl.get('name')?.value === 'CustomAttributes'
    );

    if (existingIndex !== -1){
      this.marketplaceRestrictions.insert(existingIndex, newControl);
    }
    else {
      this.marketplaceRestrictions.push(newControl);
    }
  }

  onRestrictionDeleted(index: number) {
    this.removeRestriction(index);
  }

  getFormGroup(control: any): FormGroup {
    return control as FormGroup;
  }

  private removeRestriction(index: number): void {
    this.marketplaceRestrictions.removeAt(index);
  }

  get marketplaceRestrictions(): FormArray {
    return this.marketplaceDelegationForm.get('restrictions') as FormArray;
  }

  get isDirty(): boolean {
    return this.marketplaceDelegationForm.dirty;
  }

  newCriteria(data: any) {
    this.selectedCarMarketplaceId = data.carmarketplaceId;
    this.selectedMarketplaceId = data.marketplaceId;
  }

  onSubmit() {
    let keepGoing: Boolean = true;

    this.marketplaceDelegationForm.markAllAsTouched();

    if (this.create) {
      this.marketplaceDelegationForm.value.CarMarketplaceId = this.selectedCarMarketplaceId.split("$")[0];
      this.marketplaceDelegationForm.value.MarketplaceId = this.selectedMarketplaceId;
    }

    if (this.marketplaceDelegationForm.value.CarMarketplaceId == '' || this.marketplaceDelegationForm.value.MarketplaceId == '') {
      keepGoing = false;
    }

    if (keepGoing && this.marketplaceDelegationForm.valid) {
      let newMarketplaceDelegation = new MarketplaceDelegation(
        this.marketplaceDelegation ? this.marketplaceDelegation.Id : 0,
        this.marketplaceDelegationForm.value['ApiUrl'],
        this.marketplaceDelegationForm.value['Name'],
        this.marketplaceDelegationForm.value['RecomendedBrowseNodes'],
        this.marketplaceDelegationForm.value['CarMarketplaceId'],
        this.marketplaceDelegationForm.value['CarMarketplaceName'],
        this.marketplaceDelegationForm.value['MarketplaceId'],
        this.marketplaceDelegationForm.value['MarketplaceType'],
        this.marketplaceDelegationForm.value['LogoUrl'],
        [],
      );

      let restrictions = this.marketplaceRestrictions.getRawValue();

      newMarketplaceDelegation.restrictions = restrictions;

      if (this.marketplaceDelegation!.Id === 0) {
        this.saveSub = this.marketplaceDelegationService.saveMarketplaceDelegation(newMarketplaceDelegation).subscribe(
          {
            next: (data: MarketplaceDelegation | EntityTrackerError) => this.onSaveComplete(<MarketplaceDelegation>data),
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
      else {
        newMarketplaceDelegation.Id = this.marketplaceDelegation!.Id;
        this.updateSub = this.marketplaceDelegationService.updateMarketplaceDelegation(newMarketplaceDelegation).subscribe(
          {
            next: (data: MarketplaceDelegation | EntityTrackerError) => this.onSaveComplete(<MarketplaceDelegation>data),
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
    }
    else {
      this.openDialog('Review the parameters. Some value are invalid.');
    }
  }

  getMarketplaceDelegation(id: string, mkId: string) {
    this.getSub = this.marketplaceDelegationService.getMarketplaceDelegation(id, mkId)
      .subscribe(
        {
          next: (marketplaceDelegation) => this.displayMarketplaceDelegation(<MarketplaceDelegation>marketplaceDelegation),
          error: (error: EntityTrackerError) => this.onSaveError(error)
        }
      );
  }

  displayMarketplaceDelegation(marketplaceDelegation: MarketplaceDelegation): void {
    if (this.marketplaceDelegationForm) {
      this.marketplaceDelegationForm.reset();
    }
    this.marketplaceDelegation = marketplaceDelegation;
    
    if (this.marketplaceDelegation.Id === 0) {
      this.pageTitle = 'Add Marketplace Delegation';
    } else {
      this.pageTitle = `Edit Marketplace Delegation: ${this.marketplaceDelegation.Name}`;
    }

    // Update the data on the form -> reset to manage the disabled
    if (this.marketplaceDelegation.Id === 0)//create
    {
      this.create = true;
    }

    this.marketplaceDelegationForm.reset({
      Id: this.marketplaceDelegation.Id,
      ApiUrl: this.marketplaceDelegation.ApiUrl,
      Name: this.marketplaceDelegation.Name,
      RecomendedBrowseNodes: this.marketplaceDelegation.RecomendedBrowseNodes,
      CarMarketplaceId: this.marketplaceDelegation.CarMarketplaceId,
      CarMarketplaceName: this.marketplaceDelegation.CarMarketplaceName,
      MarketplaceId: this.marketplaceDelegation.MarketplaceId,
      MarketplaceType: this.marketplaceDelegation.MarketplaceType,
      LogoUrl: this.marketplaceDelegation.LogoUrl,
      restrictions: this.marketplaceDelegation.restrictions,
    });

    this.marketplaceDelegationForm.setControl('restrictions', this.fb.array(this.buildRestrictionsFromMarketplaceDelegation(this.marketplaceDelegation.restrictions)));
  }

  private buildRestrictionsFromMarketplaceDelegation(restrictions: Restriction[] | undefined): FormGroup[] {
    let formGroups: FormGroup[] = [];

    if (restrictions != undefined) {
      for (let restriction of restrictions) {
        formGroups.push(this.buildRestriction(restriction.code, restriction.name, restriction.required, restriction.customAttributes));
      }
    };
    return formGroups;
  }

  onSaveComplete(data: MarketplaceDelegation) {
    this.marketplaceDelegationForm.reset();
    this.router.navigate(['/marketplaceDelegations']);
    this.openDialog(`Marketplace Delegation ${data.Id} saved correctly`);
  }
}


RestrictionsComponent:


import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { Form, FormArray, FormGroup, Validators } from '@angular/forms';
import { EnumRestrictions } from '../../marketpalce-delegation';
import { COMMA, ENTER } from '@angular/cdk/keycodes';
import { MatChipInputEvent } from '@angular/material/chips';

@Component({
  selector: 'pm-restrictions',
  templateUrl: './restrictions.component.html',
})
export class RestrictionsComponent implements OnInit {
  @Input() i: number = 0;
  @Input() formGroup!: FormGroup;
  @Output() onRestrictionDeleted = new EventEmitter();

  restrictionsOptions: { key: string, value: number }[] = [];
  friendlyRestrictionNames: { [key: string]: string } = {};

  readonly separatorKeysCodes: number[] = [ENTER, COMMA];
  isCustomAttributesSelected: boolean = false;

  private formCAKeysName: string = 'customAttributes';

  constructor() { }

  ngOnInit(): void {
    this.restrictionsOptions = Object.keys(EnumRestrictions)
      .filter(key => isNaN(Number(key)))
      .map(key => ({ key: key, value: EnumRestrictions[key as keyof typeof EnumRestrictions] }));

    this.friendlyRestrictionNames = {};

    for (const key in EnumRestrictions) {
      if (isNaN(Number(key))) {
        this.friendlyRestrictionNames[key] = this.addSpaces(key);
      }
    }

    //Inicializo con valores de prueba
    //this.formGroup.get(this.formCAKeysName)?.setValue('uno,dos,tres');

    this.formGroup.get('name')?.valueChanges.subscribe((selectedKey: string) => {
      this.validateDuplicateName();

      const code = EnumRestrictions[selectedKey as keyof typeof EnumRestrictions];
      this.formGroup.get('code')?.setValue(code);

      const customAttrCtrl = this.formGroup.get('customAttributes');

      if (selectedKey === 'CustomAttributes') {
        this.isCustomAttributesSelected = true;
        customAttrCtrl?.setValidators([Validators.required]);
      } else {
        this.isCustomAttributesSelected = false;
        customAttrCtrl?.clearValidators();
        customAttrCtrl?.setValue('');
      }

      customAttrCtrl?.updateValueAndValidity();
      this.formGroup.get('name')?.updateValueAndValidity();
    });
  }

  removeRestriction(index: number): void {
    this.onRestrictionDeleted.next(index);
  }

  onAddCA(event: MatChipInputEvent): void {
    const value = (event.value || '').trim();
    if (value) {
      if (!this.customAttributesList.includes(value)) {
        const updated = [...this.customAttributesList, value];

        this.formGroup.patchValue(
          {
            customAttributes: updated.join(',')
          }
        );
      }
    }
    // Clear the input value
    event.chipInput!.clear();
  }

  onRemoveCA(index: number): void {
    const current =this.customAttributesList;
    if (index >= 0 && index < current.length) {
      current.splice(index, 1);
      
      this.formGroup.patchValue(
        {
          customAttributes: current.join(',')
        }
      );
    }
  }

  splitCustomAttributes(customAttributes: string): string[] {
    const result: string[] = [];
    if (customAttributes) {
      let parts = customAttributes.split(',');
      parts.forEach((p) => {
        if (p && p !== '')
          result.push(p);
      });
    }
    return result;
  }

  get customAttributesList(): string[] {
    const value = this.formGroup.get(this.formCAKeysName)?.value;
    return value
      ? value.split(',').map((attr: string) => attr.trim()).filter(Boolean)
      : [];
  }

  private addSpaces(text: string): string {
    return text.replace(/([a-z])([A-Z])/g, '$1 $2');
  }

  private validateDuplicateName(): void {
    const parentArray = this.formGroup.parent as FormArray;
    if (!parentArray) return;

    const currentValue = this.formGroup.get('name')?.value;
    const ocurrences = parentArray.controls.filter(group =>
      group.get('name')?.value === currentValue
    );

    if (ocurrences.length > 1) {
      this.formGroup.get('name')?.setErrors({ duplicate: true });
    }
    else {
      const errors = this.formGroup.get('name')?.errors;
      if (errors && errors['duplicate']) {
        delete errors['duplicate'];
        if (Object.keys(errors).length === 0) {
          this.formGroup.get('name')?.setErrors(null);
        }
        else {
          this.formGroup.get('name')?.setErrors(errors);
        }
      }
    }
  }
}


<div [formGroup]="formGroup">
    <dl class="row">
        <dt class="col-sm-1 text-right">
            <label attr.for="{{'name' + i}}">Name</label>
        </dt>
        <dd class="col-sm-6">
            <select class="form-control"
                    id="{{'name' + i}}"
                    formControlName="name">
                <option [ngValue]="null">-- Select --</option>
                <option *ngFor="let option of restrictionsOptions"
                        [value]="option.key">
                    @if(option.key === 'CustomAttributes'){
                    * {{ friendlyRestrictionNames[option.key] }}
                    }
                    @else {
                    {{ friendlyRestrictionNames[option.key] }}
                    }
                </option>
            </select>
            <div class="row">
                <div *ngIf="isCustomAttributesSelected && !formGroup.get('name')?.hasError('duplicate')">
                    <div class="col">
                        <h4>Custom Attributes Keys</h4>
                        <mat-form-field>
                            <mat-chip-grid #chipListModel>
                                <mat-chip-row *ngFor="let ca of customAttributesList; let i=index"
                                              [editable]="true"
                                              [removable]="true"
                                              (removed)="onRemoveCA(i)">
                                    {{ca}}
                                    <button matChipRemove
                                            [attr.aria-label]="'remove ' + ca">
                                        <mat-icon>cancel</mat-icon>
                                    </button>
                                </mat-chip-row>
                                <input [matChipInputFor]="chipListModel"
                                       placeholder="Write a new key..."
                                       [matChipInputSeparatorKeyCodes]="separatorKeysCodes"
                                       [matChipInputAddOnBlur]="true"
                                       (matChipInputTokenEnd)="onAddCA($event)">
                            </mat-chip-grid>
                        </mat-form-field>
                        <div *ngIf="formGroup.get('customAttributes')?.hasError('required') && formGroup.get('customAttributes')?.touched"
                             class="text-danger">
                            You must enter at least one custom attribute
                        </div>
                        <input type="hidden"
                               formControlName="customAttributes" />
                    </div>
                </div>
            </div>
            <div *ngIf="formGroup.get('name')?.hasError('duplicate')"
                 class="text-danger">
                This restriction value is duplicated
            </div>
            <div *ngIf="formGroup.get('name')?.hasError('required') && formGroup.get('name')?.touched"
                 class="text-danger">
                This value is required
            </div>
        </dd>
        <dt class="col-sm-2 text-right">
            <label attr.for="{{'required' + i}}">Required</label>
        </dt>
        <dd class="col-sm-1">
            <div class="checkbox">
                <label>
                    <input type="checkbox"
                           formControlName="required"
                           id="{{'required' + i}}" />
                </label>
            </div>
        </dd>
        <dd class="col-sm-1 text-right">
            <a id="btnRemove"
               class="btn btn-toolbar"
               (click)="removeRestriction(i)">
                <span class="bi bi-x"></span>
            </a>
        </dd>
    </dl>
</div>
