Tengo en Angular este componente que funciona a la perfección:

import { Component, OnInit } from '@angular/core';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Observable, Subscription, map } from 'rxjs';
import { MatDialog } from '@angular/material/dialog';
import { PartnersService } from '../partners.service';
import { Partner, Setting } from '../partner';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { SimpleDialogComponent } from 'src/app/shared/simple-dialog/simple-dialog.component';
import { ActivatedRoute, Router } from '@angular/router';
import { ComponentBase } from "src/app/core/componentBase";

@Component({
  selector: 'pm-partners',
  templateUrl: './partners.component.html'
})
export class PartnersComponent extends ComponentBase implements OnInit {
  pageTitle : string = 'Partner Management';
  partner : Partner | undefined;
  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  sub3: Subscription | undefined;
  sub4: Subscription | undefined;
  partnersForm!: FormGroup;
  errorMessage: any;

  constructor( dialog: MatDialog, private fb:FormBuilder, private partnerService:PartnersService,
    private route: ActivatedRoute, private router : Router) { super(dialog);}

  get isDirty(): boolean {
      return this.partnersForm.dirty;
  }
  ngOnInit(): void {
    this.initReactiveForm();
    this.sub = this.route.paramMap.subscribe(
      params => {
        const code = params.get('code');
        //Guard in place never null
        this.getPartner(code!);
      }
    );
  }
  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
    if (this.sub3)
      this.sub3.unsubscribe();
  }
  onSettingDeleted(index: number) {
    this.removeSetting(index);
  }
  initReactiveForm() {
    this.partnersForm = this.fb.group(
      {
        id: '',
        Code: ['', [Validators.required,Validators.maxLength(10)]],
        name: ['', [Validators.required,Validators.maxLength(100)]],
        locale: ['', [Validators.required,Validators.maxLength(5)]],
        CountrySource: ['', [Validators.required,Validators.maxLength(2)]],
        countryURL: '',
        isSync : false,
        settings : this.fb.array([this.buildSetting()]),
        tenant: ['', [Validators.required,Validators.maxLength(10)]],
        waitForValidation: false,
      }
    )
  }
  buildSetting(name:string = '',value:string=''): FormGroup
  {
      return this.fb.group({
        name: [name, Validators.required],
        value: [value, Validators.required]
      });
  }
  addSetting(): void {
    this.partnerSettings.push(this.buildSetting());
  }
  private removeSetting(index:number):void
  {
    this.partnerSettings.removeAt(index);
  }
  get partnerSettings(): FormArray {
    return this.partnersForm.get('settings') as FormArray;
  }
  getFormGroup(control:any) : FormGroup
  {
      return control as FormGroup;
  }
  onSubmit() {
    if(this.partnersForm.valid)
    {
      //let newPartner = <Partner>this.partnersForm.value;
      let newPartner = new Partner(
        this.partner?this.partner.id:'0',
        this.partnersForm.value['Code'],
        this.partnersForm.value['name'],
        this.partnersForm.value['locale'],
        this.partnersForm.value['CountrySource'],
        this.partnersForm.value['countryURL'],
        this.partnersForm.value['isSync'],
        {},
        this.partnersForm.value['tenant'],
        this.partnersForm.value['waitForValidation'],
        );
      let settings = this.partnersForm.value['settings'];
      if(settings)
      {
        settings.forEach((setting: { name: string; value: string; }) => {
          newPartner.settings[setting.name] = setting.value;
        });
      }
      const p = { ...this.partner, ...newPartner };
      if(this.partner!.id === "0")
      {
        this.sub2 = this.partnerService.savePartner(p).subscribe(
          {
            next : (data : Partner | EntityTrackerError) => this.onSaveComplete(<Partner>data),
            error : (error : EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
      else
      {
        //Original Code
        p.Code = this.partner!.Code;
        this.partnerService.updatePartner(p).subscribe(
          {
            next : (data : Partner | EntityTrackerError) => this.onSaveComplete(<Partner>data),
            error : (error : EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
    }
    else
    {
      this.openDialog('Review the required parameters');
    }

  }
  getPartner(partnerCode:string) {
    this.sub3 = this.partnerService.getPartner(partnerCode)
    .subscribe(
      {
        next : (partner) => this.displayPartner(<Partner>partner),
        error : (error : EntityTrackerError) => this.onSaveError(error)
      }
    );
  }
  displayPartner(partner: Partner): void {
    if (this.partnersForm) {
      this.partnersForm.reset();
    }
    this.partner = partner;

    if (this.partner.id === '0') {
      this.pageTitle = 'Add Partner';
    } else {
      this.pageTitle = `Edit Partner: ${this.partner.name}`;
    }

    // Update the data on the form -> reset to manage the disabled
    this.partnersForm.reset({
       id : this.partner.id,
       Code: this.partner.id === '0' ? { value: this.partner.Code, disabled: false } : { value: this.partner.Code, disabled: true },
       name:this.partner.name,
       locale:this.partner.locale,
       CountrySource:this.partner.CountrySource,
       countryURL:this.partner.countryURL,
       isSync:this.partner.isSync,
       tenant:this.partner.tenant,
       waitForValidation: this.partner.waitForValidation
    });
    this.partnersForm.setControl('settings', this.fb.array(this.buildSettingFromPartner(this.partner.settings)));
  }
  buildSettingFromPartner(settings: { [name: string]: string; }): FormGroup[] {
    let formGroups:FormGroup[] = [];

    let settingsForm :Setting[]=[];
    if(settings)
    {
      for (let key in settings) {
        let value = settings[key];
        formGroups.push(this.buildSetting(key,value));
      }
    };
    return formGroups;
  }

  onSaveComplete(data:Partner) {
    this.partnersForm.reset();
    this.router.navigate(['/partners']);
    this.openDialog(`Partner ${this.partner?.Code} saved correctly`);
  }


}


<div class="row omega-search-nav">
    <div class="col">
        <h2>{{pageTitle}}</h2>
    </div>
</div>
<div class="grid-content">
    <form novalidate
          [formGroup]="partnersForm"
          (ngSubmit)="onSubmit()">
        <div class="row">
            <div class="col-md-4">
                <div class="card card-default">
                    <div class="card-body">
                        <div class="form-group">
                            <!-- *ngIf="partnersForm.get('id')===undefined || (partnersForm.get('id')!==undefined && partnersForm.get('id')!.value==='0')" -->
                            <label for="Code"
                                   class="control-label">Code *</label>
                            <input formControlName="Code"
                                   class="form-control"
                                   id="Code"
                                   [ngClass]="{'is-invalid': partnersForm.get('Code')?.touched && !partnersForm.get('Code')?.valid}" />
                            <span class="invalid-feedback">
                                * Required
                            </span>
                            <!-- <label title="Code can't be changed" formControlName="Code" class="form-control" 
                           *ngIf="partnersForm.get('id')!==undefined && partnersForm.get('id')!.value!=='0'">{{partnersForm.get('Code')!.value}}</label> -->
                        </div>
                        <div class="form-group">
                            <label for="Name"
                                   class="control-label">Name *</label>
                            <input formControlName="name"
                                   class="form-control"
                                   id="Name"
                                   [ngClass]="{'is-invalid': partnersForm.get('name')?.touched && !partnersForm.get('name')?.valid}">
                            <span class="invalid-feedback">
                                * Required
                            </span>
                        </div>
                        <div class="form-group">
                            <label for="CountrySource"
                                   class="control-label">Country Source *</label>
                            <input formControlName="CountrySource"
                                   class="form-control"
                                   id="CountrySource"
                                   [ngClass]="{'is-invalid': partnersForm.get('CountrySource')?.touched && !partnersForm.get('CountrySource')?.valid}">
                            <span class="invalid-feedback">
                                * Required
                            </span>
                        </div>
                        <div class="form-group">
                            <label for="Locale"
                                   class="control-label">Locale *</label>
                            <input formControlName="locale"
                                   class="form-control"
                                   id="Locale"
                                   [ngClass]="{'is-invalid': partnersForm.get('locale')?.touched && !partnersForm.get('locale')?.valid}">
                            <span class="invalid-feedback">
                                * Required
                            </span>
                        </div>
                        <div class="form-group">
                            <label for="CountryURL"
                                   class="control-label">Country Url</label>
                            <input formControlName="countryURL"
                                   class="form-control"
                                   id="CountryURL" />
                        </div>
                        <div class="form-group">
                            <label for="Tenant"
                                   class="control-label">Tenant *</label>
                            <input formControlName="tenant"
                                   class="form-control"
                                   id="Tenant"
                                   [ngClass]="{'is-invalid': partnersForm.get('tenant')?.touched && !partnersForm.get('tenant')?.valid}">
                            <span class="invalid-feedback">
                                * Required
                            </span>
                        </div>
                        <div class="form-group">
                            <label for="IsSync"
                                   class="control-label">Is Sync</label>
                            <div class="checkbox">
                                <label>
                                    <input type="checkbox"
                                           formControlName="isSync"
                                           id="IsSync" />
                                </label>
                            </div>
                        </div>
                        <div class="form-group">
                            <label for="WaitForValidation"
                                   class="control-label">Wait for Validation</label>
                            <div class="checkbox">
                                <label>
                                    <input type="checkbox"
                                           formControlName="waitForValidation"
                                           id="WaitForValidation" />
                                </label>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            <div class="col-md-6">
                <div class="card card-default">
                    <div class="card-body">
                        <div id="field-list">
                            <ng-container formArrayName="settings"
                                 *ngFor="let setting of partnerSettings.controls; let i=index">
                                    <pm-settings [i] = "i" [formGroup]="getFormGroup(setting)" (onSettingDeleted)="onSettingDeleted($event)"></pm-settings>
                            </ng-container>
                        </div>
                    </div>
                    <div class="card-footer text-right"><button class="btn btn-outline-primary"
                                type="button"
                                [title]="partnerSettings.valid ? 'Add more' : 'Disabled until the existing setting data is valid'"
                                [disabled]="!partnerSettings.valid"
                                (click)="addSetting()">
                            Add more
                        </button></div>
                </div>
            </div>
            <div class="col-md-12">
                <br />
                <input type="submit"
                       class="btn btn-secondary"
                       value="Save" /> | <a [routerLink]="['/partners']"
                   class="btn btn-outline-secondary">Back to List</a>
            </div>
        </div>
    </form>
</div>


El cual hace referencia a este componente:

import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { FormGroup } from '@angular/forms';
import { PartnersService } from '../../partners.service';

@Component({
  selector: 'pm-settings',
  templateUrl: './settings.component.html'
})
export class SettingsComponent implements OnInit {
  @Input() i:number = 0;
  @Input() formGroup!: FormGroup;
  @Output() onSettingDeleted = new EventEmitter();
  constructor() { }

  ngOnInit(): void {
  }
  removeSetting(index:number):void
  {
    this.onSettingDeleted.next(index);
  }

}


Hasta ahí todo funciona perfectamente.

Estoy añadiendo otro componente que tiene que seguir la misma dinámica. Es este:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Subscription } from 'rxjs';
import { MatDialog } from '@angular/material/dialog';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { SimpleDialogComponent } from 'src/app/shared/simple-dialog/simple-dialog.component';
import { ActivatedRoute, Router } from '@angular/router';
import { EnumRestrictions, MarketplaceDelegation } from '../marketpalce-delegation';
import { MarketplaceDelegationService } from '../marketplaceDelegation.service';
import { ComponentBase } from "src/app/core/componentBase";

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
        restrictions: this.fb.array([this.buildRestriction()]),
      }
    )
  }

  buildRestriction(name: string = '', required: boolean = false): FormGroup {
    return this.fb.group({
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

  getFormGroup(control:any) : FormGroup
  {
      return control as FormGroup;
  }

  private removeRestriction(index:number):void
  {
    this.marketplaceRestrictions.removeAt(index);
  }

  get marketplaceRestrictions(): FormArray {
    return this.marketplaceDelegationForm.get('restrictions') as FormArray;
  }

  get isDirty(): boolean {
    return this.marketplaceDelegationForm.dirty;
  }

  newCriteria(data: any) {
    console.log(data);
    this.selectedCarMarketplaceId = data.carmarketplaceId;
    this.selectedMarketplaceId = data.marketplaceId;
  }

  onSubmit() {
    let keepGoing: Boolean = true;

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
        this.marketplaceDelegationForm.value['Restrictions'],
      );

      const p = { ...this.marketplaceDelegation, ...newMarketplaceDelegation };

      if (this.marketplaceDelegation!.Id === 0) {
        this.saveSub = this.marketplaceDelegationService.saveMarketplaceDelegation(p).subscribe(
          {
            next: (data: MarketplaceDelegation | EntityTrackerError) => this.onSaveComplete(<MarketplaceDelegation>data),
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
      else {
        p.Id = this.marketplaceDelegation!.Id;
        this.updateSub = this.marketplaceDelegationService.updateMarketplaceDelegation(p).subscribe(
          {
            next: (data: MarketplaceDelegation | EntityTrackerError) => this.onSaveComplete(<MarketplaceDelegation>data),
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
    }

    else {
      this.openDialog('Review the required parameters');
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
      Restrictions: this.marketplaceDelegation.restrictions
    });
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

            <div class="col-md-6">
                <div class="card card-default">
                    <div class="card-body">
                        <div id="field-list">
                            <ng-container formArrayName="restrictions"
                                          *ngFor="let restriction of marketplaceDelegation.restrictions; let i=index">
                                <pm-restrictions [i]="i"
                                                 [formGroup]="getFormGroup(restriction)"
                                                 (onRestrictionDeleted)="onRestrictionDeleted($event)"></pm-restrictions>
                            </ng-container>
                        </div>
                    </div>
                    <div class="card-footer text-right">
                        <button class="btn btn-outline-primary"
                                type="button"
                                [title]="marketplaceRestrictions.valid ? 'Add more' : 'Disabled until the existing restriction data is valid'"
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

Que hace referencia a este:

import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { FormGroup } from '@angular/forms';

@Component({
  selector: 'pm-restrictions',
  templateUrl: './restrictions.component.html',
})
export class RestrictionsComponent implements OnInit {
  @Input() i: number = 0;
  @Input() formGroup!: FormGroup;
  @Output() onRestrictionDeleted = new EventEmitter();

  constructor() { }

  ngOnInit(): void {
  }

  removeRestriction(index:number):void
  {
    this.onRestrictionDeleted.next(index);
  }
}


Por qué me da este error?

Error: src/app/marketplaceDelegations/marketplaceDelegations/marketplaceDelegations.component.html:116:95 - error TS2345: Argument of type 'Event' is not assignable to parameter of type 'number'.

116                                                  (onRestrictionDeleted)="onRestrictionDeleted($event)"></pm-restrictions>
                                                                                                  ~~~~~~

  src/app/marketplaceDelegations/marketplaceDelegations/marketplaceDelegations.component.ts:14:16
    14   templateUrl: './marketplaceDelegations.component.html'
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component MarketplaceDelegationsComponent.