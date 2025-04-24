En el formulario padre tengo esto:

                       <div id="field-list">
                            <ng-container formArrayName="restrictions"
                                          *ngFor="let restriction of marketplaceRestrictions.controls; let i=index">
                                <pm-restrictions [i]="i"
                                                 [formGroup]="getFormGroup(restriction)"
                                                 (onRestrictionDeleted)="onRestrictionDeleted(i)"></pm-restrictions>
                            </ng-container>
                        </div>

y esto:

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
      customAttributes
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


Ahora en el componente RestrictionsComponent necesito mostrar en el mat-chip-listbox los CustomAttributes (que vendrán separados por comas)