Te paso un ejemplo de otro componente que hereda de CampaignModificationSectionBase y que sí que está funcionando:

import { Component, HostListener, OnDestroy, OnInit } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute, Router } from '@angular/router';
import { map, Subscription } from 'rxjs';
import { CampaignDetailResolved } from "../../CampaignDetailResolved";
import { CustomAttributeDetail } from '../../campaign-detail';
import { CampaignModificationSectionBase } from '../campaign-modification-section-base';
import { DatePipe } from '@angular/common';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { CampaignModificationFormStatusService, TabType } from '../../campaign-modification-form-status.service';
import { MapperCampaignDataService } from '../../mapper-campaign-data-service';
import { CampaignModificationMapperService } from '../../campaign-modification-mapper.service';
import { CampaignModificationService } from '../../campaign-modification.service';
import { AuthService } from 'src/app/core/auth.service';
import { PolicyTypes } from 'src/app/core/common';

@Component({
  selector: 'pm-custom-attributes',
  templateUrl: './custom-attributes.component.html',
  styleUrls: ['./custom-attributes.component.css']
})
export class CustomAttributesComponent extends CampaignModificationSectionBase implements OnInit, OnDestroy {
  subKeys: Subscription | undefined;
  myData: CustomAttributeDetail[] | undefined;
  customAttributesKeys: string[] | undefined;
  constructor(private fb: FormBuilder, authService: AuthService, route: ActivatedRoute, undoService: MapperCampaignDataService,
    campaignModificationFormStatusService: CampaignModificationFormStatusService,
    campaignModificationService: CampaignModificationService,
    campaignModificationMapperService: CampaignModificationMapperService,
    dialog: MatDialog, datePipe: DatePipe) {
    super(dialog, campaignModificationFormStatusService, campaignModificationService, campaignModificationMapperService, route, undoService, datePipe, TabType.Metadata, authService);
    this.initForm();
  }
  override ngOnInit(): void {
    super.ngOnInit();
    var subKeys = this.campaignModificationService.getCustomAttributesKeys(this.campaignDetailResolved?.campaignDetail?.countrySource)
      .pipe(map(data =>(<string>data).split(','))).subscribe(
        {
          next: (data) => {
            this.customAttributesKeys = data;
          },
          error: (err) => {
            console.error('Error retrieving custom attributes');
            return;

          }
        });
  }
  override ngOnDestroy(): void {
    if (this.subKeys)
      this.subKeys.unsubscribe();
    super.ngOnDestroy();
  }
  protected override initForm(): void {
    this.parentForm = this.fb.group(
      {
        customAttributes: this.fb.array([this.buildCA()])
      }
    )
    this.checkManagementPolicy()
  }
  protected override onSubmit(): boolean {
    if (this.parentForm?.valid) {
      if (this.campaignDetailResolved?.campaignModificationEntity) {
        this.campaignDetailResolved.campaignModificationEntity.customAttributes = [...this.parentForm.value.customAttributes];
        this.markPristine(false);
        return true;
      }
      else {
        console.error('No custom attributes to store');
      }
    }
    else {
      this.markAllAsTouched();
    }
    return false;
  }
  protected override loadInitialInformation(): void {
    let data = this.campaignDetailResolved?.campaignModificationEntity?.customAttributes;
    if (data) {
      this.parentForm.setControl('customAttributes', this.fb.array(this.buildCAFromList(data)));
    }
    this.checkManagementPolicy()
  }
  buildCA(key: string = '', value: string = ''): FormGroup {

    return this.fb.group({
      key: [key, [Validators.maxLength(50), Validators.required]],
      value: [value, [Validators.maxLength(500)]]
    });
  }
  private buildCAFromList(cas: CustomAttributeDetail[] | undefined): FormGroup[] {
    let formGroups: FormGroup[] = [];
    if (cas && cas?.length > 0) {
      if (cas) {
        cas.forEach(item => {
          let offersCreateFieldsFB = this.buildCA(item.key, item.value);
          formGroups.push(offersCreateFieldsFB);
        });
      };
    }
    return formGroups;
  }
  onCADeleted(index: number) {
    this.removeCA(index);
  }
  protected addCA(): void {
    this.parentCA.push(this.buildCA());
    this.markDirty(true);
  }
  private removeCA(index: number): void {
    this.parentCA.removeAt(index);
    this.markDirty(true);
  }
  get parentCA(): FormArray {
    return this.parentForm.get('customAttributes') as FormArray;
  }

}
