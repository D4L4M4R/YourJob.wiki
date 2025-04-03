Este es el componente RestrictionsComponent:

import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { Form, FormArray, FormGroup } from '@angular/forms';
import { EnumRestrictions } from '../../marketpalce-delegation';

@Component({
  selector: 'pm-restrictions',
  templateUrl: './restrictions.component.html',
})
export class RestrictionsComponent implements OnInit {
  @Input() i: number = 0;
  @Input() formGroup!: FormGroup;
  @Output() onRestrictionDeleted = new EventEmitter();

  restrictionsOptions: { key: string, value: number }[] = [];

  friendlyRestrictionNames: { [key: string]: string } = {
    Title: 'Title',
    NumberOfDoors: 'Number of doors'
  };

  constructor() { }

  ngOnInit(): void {
    this.restrictionsOptions = Object.keys(EnumRestrictions)
      .filter(key => isNaN(Number(key)))
      .map(key => ({ key: key, value: EnumRestrictions[key as keyof typeof EnumRestrictions] }));

    this.formGroup.get('name')?.valueChanges.subscribe(() => {
      this.validateDuplicateName();
    });
  }

  removeRestriction(index: number): void {
    this.onRestrictionDeleted.next(index);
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
                        [value]="option.value">
                    {{ friendlyRestrictionNames[option.key] }}
                </option>
            </select>
            <div *ngIf="formGroup.get('name')?.hasError('duplicate')" class="text-danger">
                This restriction value is duplicated
            </div>
            <div *ngIf="formGroup.get('name')?.hasError('required') && formGroup.get('name')?.touched" class="text-danger">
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

Y este MarketplaceDelegationsComponent:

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

  buildRestriction(code: number | undefined = undefined, name: string = '', required: boolean = false): FormGroup {
    return this.fb.group({
      code: [code],
      name: [name, Validators.required],
      required
    });
  }

  addRestriction(): void {
    this.marketplaceRestrictions.push(this.buildRestriction());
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
        formGroups.push(this.buildRestriction(restriction.code, restriction.name, restriction.required));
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


<div class="row omega-search-nav">
    <div class="col">
        <h2>{{pageTitle}}</h2>
    </div>
</div>
<div class="grid-content">
    <form novalidate
          #acsForm="ngForm"
          [formGroup]="marketplaceDelegationForm"
          (ngSubmit)="onSubmit()">
        <div class="row">
            <div class="col-md-4">
                <div class="card card-default">
                    <div class="card-body">

                        <div class="form-group"
                             *ngIf="create===false">
                            <label for="Id"
                                   class="control-label">Id</label>
                            <input formControlName="Id"
                                   [readonly]="!create"
                                   class="form-control"
                                   id="Id"
                                   [ngClass]="{'is-invalid': (acsForm.submitted || marketplaceDelegationForm.get('Id')?.touched) && !marketplaceDelegationForm.get('Id')?.valid}">
                            <span class="invalid-feedback">
                                * Required
                            </span>
                        </div>

                        <pm-carMarketplace [useMarketplaceId]="true"
                                           (onDataPopulated)="newCriteria($event)"
                                           *ngIf="create===true"></pm-carMarketplace>

                        <div class="form-group"
                             *ngIf="create===false">
                            <label for="MarketplaceId"
                                   class="control-label">Marketplace Id *</label>
                            <input formControlName="MarketplaceId"
                                   [readonly]="!create"
                                   class="form-control"
                                   id="MarketplaceId"
                                   [ngClass]="{'is-invalid': (acsForm.submitted || marketplaceDelegationForm.get('MarketplaceId')?.touched) && !marketplaceDelegationForm.get('MarketplaceId')?.valid}">
                            <span class="invalid-feedback">
                                * Required
                            </span>
                        </div>
                        <div class="form-group"
                             *ngIf="create===false">
                            <label for="MarketplaceType"
                                   class="control-label">Marketplace Type *</label>
                            <input formControlName="MarketplaceType"
                                   [readonly]="!create"
                                   class="form-control"
                                   id="MarketplaceType"
                                   [ngClass]="{'is-invalid': (acsForm.submitted || marketplaceDelegationForm.get('MarketplaceType')?.touched) && !marketplaceDelegationForm.get('MarketplaceType')?.valid}">
                            <span class="invalid-feedback">
                                * Required
                            </span>
                        </div>
                        <div class="form-group">
                            <label for="ApiUrl"
                                   class="control-label">Api Url *</label>
                            <input formControlName="ApiUrl"
                                   class="form-control"
                                   id="ApiUrl"
                                   [ngClass]="{'is-invalid': (acsForm.submitted || marketplaceDelegationForm.get('ApiUrl')?.touched) && !marketplaceDelegationForm.get('ApiUrl')?.valid}">
                            <span class="invalid-feedback">
                                * Required
                            </span>
                        </div>
                        <div class="form-group">
                            <label for="Name"
                                   class="control-label">Name *</label>
                            <input formControlName="Name"
                                   class="form-control"
                                   id="Name"
                                   [ngClass]="{'is-invalid': (acsForm.submitted || marketplaceDelegationForm.get('Name')?.touched) && !marketplaceDelegationForm.get('Name')?.valid}">
                            <span class="invalid-feedback">
                                * Required
                            </span>
                        </div>
                        <div class="form-group">
                            <label for="RecomendedBrowseNodes"
                                   class="control-label">Recomended Browse Nodes *</label>
                            <input formControlName="RecomendedBrowseNodes"
                                   class="form-control"
                                   id="RecomendedBrowseNodes"
                                   [ngClass]="{'is-invalid': (acsForm.submitted || marketplaceDelegationForm.get('RecomendedBrowseNodes')?.touched) && !marketplaceDelegationForm.get('RecomendedBrowseNodes')?.valid}">
                            <span class="invalid-feedback">
                                * Required
                            </span>
                        </div>
                        <div class="form-group">
                            <label for="LogoUrl"
                                   class="control-label">LogoUrl *</label>
                            <input formControlName="LogoUrl"
                                   class="form-control"
                                   id="LogoUrl"
                                   [ngClass]="{'is-invalid': (acsForm.submitted || marketplaceDelegationForm.get('LogoUrl')?.touched) && !marketplaceDelegationForm.get('LogoUrl')?.valid}">
                            <span class="invalid-feedback">
                                * Required
                            </span>
                        </div>
                    </div>
                </div>
            </div>

            <div class="col-md-8">
                <div class="card card-default">
                    <div class="card-body">
                        <div id="field-list">
                            <ng-container formArrayName="restrictions"
                                          *ngFor="let restriction of marketplaceRestrictions.controls; let i=index">
                                <pm-restrictions [i]="i"
                                                 [formGroup]="getFormGroup(restriction)"
                                                 (onRestrictionDeleted)="onRestrictionDeleted(i)"></pm-restrictions>
                            </ng-container>
                        </div>
                    </div>
                    <div class="card-footer text-right">
                        <button class="btn btn-outline-primary"
                                type="button"
                                [title]="marketplaceRestrictions.valid ? 'Add more' : 'Disabled until the existing setting data is valid'"
                                [disabled]="!marketplaceRestrictions.valid"
                                (click)="addRestriction()">
                            Add more
                        </button>
                    </div>
                </div>
            </div>

            <div class="col-md-12">
                <br />
                <input type="submit"
                       class="btn btn-secondary"
                       value="Save" /> | <a [routerLink]="['/marketplaceDelegations']"
                   class="btn btn-outline-secondary">Back to List</a>
            </div>
        </div>
    </form>
</div>

Necesito saber por qué cuando añado restricciones y le doy a enviar los datos en el onSubmit, los códigos de las restricciones están a null