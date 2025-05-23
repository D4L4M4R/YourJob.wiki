Tengo este componente:

import { Component, Input, OnDestroy, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { NoteDetail } from '../../campaign-detail';
import { NoteModificationService } from '../note-modification.service';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { Subscription } from 'rxjs';
import { AuthService } from 'src/app/core/auth.service';
import { CampaignModificationSectionBase } from '../../campaign-modification-sections/campaign-modification-section-base';
import { DatePipe } from '@angular/common';
import { CampaignModificationFormStatusService, TabType } from '../../campaign-modification-form-status.service';
import { CampaignModificationService } from '../../campaign-modification.service';
import { CampaignModificationMapperService } from '../../campaign-modification-mapper.service';
import { ActivatedRoute } from '@angular/router';
import { MapperCampaignDataService } from '../../mapper-campaign-data-service';

@Component({
  selector: 'pm-notes-orchestrator',
  templateUrl: './notes-orchestrator.component.html',
  styleUrls: ['./notes-orchestrator.component.css']
})
export class NotesOrchestratorComponent extends CampaignModificationSectionBase implements OnInit, OnDestroy {
  notes: NoteDetail[] = [];
  form!: FormGroup;
  status: FormStatus = FormStatus.Read;
  disabled = false;

  private sub1: Subscription | undefined;

  constructor(
    private fb: FormBuilder,
    private noteModificationService: NoteModificationService,
    route: ActivatedRoute,
    undoService: MapperCampaignDataService,
    authService: AuthService,
    campaignModificationFormStatusService: CampaignModificationFormStatusService,
    campaignModificationService: CampaignModificationService,
    campaignModificationMapperService: CampaignModificationMapperService,
    dialog: MatDialog,
    datePipe: DatePipe
  ) {
    super(dialog, campaignModificationFormStatusService, campaignModificationService, campaignModificationMapperService, route, undoService, datePipe, TabType.Metadata, authService);
  }

  override ngOnInit(): void {
    if (!this.hasModificationPermission()) {
      this.disabled = true;
    }

    this.sub1 = this.noteModificationService.formStatusAction$.subscribe(
      (status: FormStatus) => {
        this.status = status;
      }
    );

    console.log("ngOnInit...");
  }

  override ngOnDestroy(): void {
    if (this.sub1)
      this.sub1.unsubscribe();
  }

  protected override initForm(): void {
    this.form = this.fb.group({
      id: [null],
      date: [null],
      isPersonal: [false, [Validators.required]],
      content: [null, [Validators.required]]
    });

    console.log("initForm...");

    this.checkManagementPolicy()
  }

  protected override loadInitialInformation(): void {

    console.log("loadInitialInformation...");
    // let data = this.campaignDetailResolved?.campaignModificationEntity?.customAttributes;
    // if (data) {
    //   this.parentForm.setControl('customAttributes', this.fb.array(this.buildCAFromList(data)));
    // }
    this.notes = [
      {
        id: 1,
        date: new Date(),
        isPersonal: true,
        content: `
            Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
    
    Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
    
    Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
            `
      },
      {
        id: 2,
        date: new Date(),
        isPersonal: true,
        content: `
            Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
    
    Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
    
    Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
            `
      },
      {
        id: 3,
        date: new Date(),
        isPersonal: false,
        content: `
            Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
    
    Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
    
    Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
            `
      },

    ];

    this.checkManagementPolicy()
  }

  protected override onSubmit(): boolean {
    console.log("onSubmit...");

    if (this.parentForm?.valid) {
      // if (this.campaignDetailResolved?.campaignModificationEntity) {
      //   this.campaignDetailResolved.campaignModificationEntity.customAttributes = [...this.parentForm.value.customAttributes];
      //   this.markPristine(false);
      //   return true;
      // }
      // else {
      //   console.error('No custom attributes to store');
      // }
    }
    else {
      this.markAllAsTouched();
    }
    return false;
  }

  addItem(): void {
    this.noteModificationService.setFormStatus(FormStatus.New);
    this.noteModificationService.setCurrentNote({ index: -1, data: undefined });
  }

  cancelEdit(): void {
    this.noteModificationService.setFormStatus(FormStatus.Read);
    this.noteModificationService.setCurrentNote(undefined);
  }

  saveItem(noteData: NoteDetail): void {

    console.log('noteData:');
    console.log(noteData);

    if (this.status === FormStatus.New) {
      this.form.setValue(noteData);
    }
    else if (this.status === FormStatus.Edit) {
      this.form.setValue(noteData);
    }
    this.noteModificationService.setFormStatus(FormStatus.Read);
    this.noteModificationService.setCurrentNote(undefined);
  }

  editItem(index: number): void {
    const editingNote = this.notes[index];

    this.form.setValue(editingNote);

    this.noteModificationService.setFormStatus(FormStatus.Edit);
    this.noteModificationService.setCurrentNote({ index: index, data: editingNote });
  }

  deleteItem(index: number): void {
    this.notes.splice(index, 1);
    this.noteModificationService.setFormStatus(FormStatus.Read);
    this.noteModificationService.setCurrentNote(undefined);
  }
}

Y estos son los componentes de los que hereda:

import { Directive, HostListener } from "@angular/core";
import { FormGroup } from "@angular/forms";
import { MatDialog } from "@angular/material/dialog";
import { Observable, of } from "rxjs";
import { CampaignModificationFormStatusService, TabType } from "../campaign-modification-form-status.service";
import { ActivatedRoute } from "@angular/router";
import { MapperCampaignDataService } from "../mapper-campaign-data-service";
import { DatePipe } from "@angular/common";
import { CampaignModificationService } from "../campaign-modification.service";
import { CampaignModificationMapperService } from "../campaign-modification-mapper.service";
import { CampaignModificationGlobalSectionBase } from "./campaign-modification-global-section-base";
import { AuthService } from "src/app/core/auth.service";
import { PolicyTypes } from "src/app/core/common";
import { BreadcrumbService } from "src/app/shared/breadcrumb/breadcrumbService";

@Directive()
export abstract class CampaignModificationSectionBase extends CampaignModificationGlobalSectionBase {
       
    parentForm!: FormGroup;
    protected parentValid : boolean = true;
    constructor(dialog: MatDialog,
        campaignModificationFormStatusService: CampaignModificationFormStatusService,
        campaignModificationService: CampaignModificationService,
        campaignModificationMapperService : CampaignModificationMapperService,
        route: ActivatedRoute,
        private undoService: MapperCampaignDataService,        
        datePipe: DatePipe,
        tabType: TabType,
        authService: AuthService) {
        super(dialog,campaignModificationFormStatusService,campaignModificationService,campaignModificationMapperService,
          route,datePipe,tabType,2,authService);
    }
    @HostListener('window:beforeunload', ['$event'])
    unloadNotification($event: any): void {
      if (this.parentForm.dirty) {
        $event.returnValue = true;
      }
    }
    override ngOnInit(): void {
      super.ngOnInit();
        this.sub2 = this.parentForm.statusChanges.subscribe(status => {
            this.markDirty(true);
            this.parentValid = this.parentForm.valid;
        }) 
    }
    override ngOnDestroy(): void {  
      super.ngOnDestroy();      
        if (this.sub2)
            this.sub2.unsubscribe();        
    }   
    protected onUndoChanges(): void {
        if (this.campaignDetailResolved) {
            this.undoService.UndoSecondaryInfo(this.campaignDetailResolved);
            this.loadInitialInformation();
            this.markPristine(true);            
        }
    }
    protected markDirty(markTouched:boolean) {
        this.parentForm.markAsDirty();
        if(markTouched)
            this.campaignModificationFormStatusService.setFormStatuses(this.tabType, true);
    }
    protected markPristine(markTouched:boolean) {
      this.parentForm.markAsPristine();   
      if(markTouched)
          this.campaignModificationFormStatusService.setFormStatuses(this.tabType, false);     
    }
    protected markAllAsTouched() {
        if (this.parentForm) {
            Object.keys(this.parentForm.controls).forEach(field => {
                const control = this.parentForm.get(field);
                control?.markAsTouched({ onlySelf: true });
            });
            if (this.unitOfMeasureControls)
                this.unitOfMeasureControls.forEach(c => c.markAsTouched());
            if (this.listControls)
                this.listControls.forEach(c => c.markAsTouched());
            if (this.listCommaControls)
                this.listCommaControls.forEach(c => c.markAsTouched());
            if (this.listTextWithMaster)
                this.listTextWithMaster.forEach(c => c.markAsTouched());
            if (this.maintenance)
                this.maintenance.forEach(c => c.markAsTouched());
            if (this.ca)
                this.ca.forEach(c => c.markAsTouched());
            if(this.options)
                this.options.forEach(c => c.markAsTouched());
            if (this.bp)
              this.bp.forEach(c => c.markAsTouched());
            if (this.bp2)
                this.bp2.forEach(c => c.markAsTouched());
        }
    }
    canDeactivate(): Observable<boolean> {
         if(this.hasModificationPermission())
             return this.canDeactivateBase(this.parentForm.valid,this.parentForm.enabled);
         else
            return of(true);
    }    

    protected checkManagementPolicy(){
        if(!this.hasModificationPermission())
            this.parentForm.disable();
    }
    
}

import { Directive, QueryList, ViewChildren } from "@angular/core";
import { FormGroup } from "@angular/forms";
import { UnitOfMeasureComponent } from "../controls/unit-of-measure/unit-of-measure.component";
import { ListControlComponent } from "../controls/list-control/list-control.component";
import { ListCommaSeparatedControlComponent } from "../controls/list-comma-separated-control/list-comma-separated-control.component";
import { TextWithMasterComponentComponent } from "../controls/text-with-master-component/text-with-master-component.component";
import { ComponentBase } from "src/app/core/componentBase";
import { MatDialog, MatDialogRef } from "@angular/material/dialog";
import { Observable, Subscription, map, of } from "rxjs";
import { ConfirmDialogSimplyComponent } from "src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component";
import { CampaignModificationFormStatusService, TabType } from "../campaign-modification-form-status.service";
import { CampaignDetailResolved } from "../CampaignDetailResolved";
import { ActivatedRoute } from "@angular/router";
import { DatePipe } from "@angular/common";
import { MaintenanceInfoItemComponent } from "./maintenance-information/controls/maintenance-info-item/maintenance-info-item.component";
import { CustomAttributesItemComponent } from "./custom-attributes/custom-attributes-item/custom-attributes-item.component";
import { EntityTrackerError } from "src/app/core/entityTrackerError";
import { CampaignModificationService } from "../campaign-modification.service";
import { CampaignModificationMapperService } from "../campaign-modification-mapper.service";
import ConfirmDialogSummaryComponent from "src/app/shared/confirm-dialog-summary/confirm-dialog-summary.component";
import { BulletpointsComponent } from "../controls/bulletpoints/bulletpoints.component";
import { EnumStatusApiCall } from "src/app/enums/enumStatusApiCall";
import { ResumeApiCallsDialogEntity } from "src/app/shared/resume-api-calls-dialog/resume-api-calls-dialog-entity";
import { ResumeApiCallsDialogComponent } from "src/app/shared/resume-api-calls-dialog/resume-api-calls-dialog.component";
import { apiCallDetail } from "src/app/shared/resume-api-calls-dialog/apiCallDetail";
import { AuthService } from "src/app/core/auth.service";
import { PolicyTypes } from "src/app/core/common";
import { OptionsComponent } from "./options/options.component";
import { OptionItemComponent } from "./options/option-item.component";
import { BulletpointComponent } from "../controls/bulletpoints/bulletpoint/bulletpoint.component";
import { CarStatusTypes } from "src/app/enums/enumCarStatusTypes";
import { CampaignDetail } from "../campaign-detail";
import { CampaignModificationEntity } from "../campaign-modification-entity";
import { CampaignCreation } from "../campaign-edit";
import { BreadcrumbService } from "src/app/shared/breadcrumb/breadcrumbService";
import { CampaignStatusTypes } from "src/app/enums/enumCampaignStatusTypes";

@Directive()
export abstract class CampaignModificationGlobalSectionBase extends ComponentBase {
  @ViewChildren(UnitOfMeasureComponent) unitOfMeasureControls: QueryList<UnitOfMeasureComponent> | undefined;
  @ViewChildren(ListControlComponent) listControls: QueryList<ListControlComponent> | undefined;
  @ViewChildren(ListCommaSeparatedControlComponent) listCommaControls: QueryList<ListCommaSeparatedControlComponent> | undefined;
  @ViewChildren(TextWithMasterComponentComponent) listTextWithMaster: QueryList<TextWithMasterComponentComponent> | undefined;
  @ViewChildren(MaintenanceInfoItemComponent) maintenance: QueryList<MaintenanceInfoItemComponent> | undefined;
  @ViewChildren(CustomAttributesItemComponent) ca: QueryList<CustomAttributesItemComponent> | undefined;
  @ViewChildren(BulletpointComponent) bp: QueryList<BulletpointComponent> | undefined;
  @ViewChildren(BulletpointsComponent) bp2: QueryList<BulletpointsComponent> | undefined;
  @ViewChildren(OptionItemComponent) options: QueryList<OptionItemComponent> | undefined;
  _formStatuses: Map<TabType, boolean> | undefined;
  campaignDetailResolved: CampaignDetailResolved | undefined;
  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  sub3: Subscription | undefined;
  subFormStatuses: Subscription | undefined;
  subModify: Subscription | undefined;
  level: number;
  customAttributesKeys$!: Observable<string[] | undefined>;
  constructor(dialog: MatDialog,
    protected campaignModificationFormStatusService: CampaignModificationFormStatusService,
    protected campaignModificationService: CampaignModificationService,
    protected campaignModificationMapperService: CampaignModificationMapperService,
    private route: ActivatedRoute,
    private datePipe: DatePipe,
    protected tabType: TabType,
    level: number,
    private authService: AuthService) {
    super(dialog);
    this.level = level;
  }
  protected abstract initForm(): void;
  protected abstract onSubmit(): boolean;
  protected abstract markPristine(markDirty: boolean): void;
  protected abstract loadInitialInformation(): void;
  protected abstract canDeactivate(): Observable<boolean>;


  ngOnInit(): void {
    //Get the current status of the forms
    this._formStatuses = this.campaignModificationFormStatusService.getAllFormStatuses();
    //Get the update status of the forms
    this.subFormStatuses = this.campaignModificationFormStatusService.formStatuses$.subscribe(s => {
      this._formStatuses = s;
    })
    this.sub3 = this.campaignModificationFormStatusService.sendAPI$.subscribe(() => {
      let result = this.onSubmit();
      if (result)
        this.callAPI();
    });
    if (this.level === 1) {
      this.sub = this.route.parent!.data.subscribe(data => {
        this.campaignDetailResolved = data['resolvedData'] as CampaignDetailResolved;
        if (this.campaignDetailResolved.error) {
          this.openDialog(this.campaignDetailResolved.error);
        }
        else {
          this.loadInitialInformation();
          this.markPristine(false);
        }
      });
    }
    else {
      this.sub = this.route.parent!.parent!.data.subscribe(data => {
        this.campaignDetailResolved = data['resolvedData'] as CampaignDetailResolved;
        if (this.campaignDetailResolved.error) {
          this.openDialog(this.campaignDetailResolved.error);
        }
        else {
          this.loadInitialInformation();
          this.markPristine(false);
        }
      });
    }
  }
  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
    if (this.sub3)
      this.sub3.unsubscribe();
    if (this.subModify)
      this.subModify.unsubscribe();
    if (this.subFormStatuses)
      this.subFormStatuses.unsubscribe();
  }

  protected openConfirmDialog(isValid: boolean): Observable<boolean> {
    if (!isValid) {
      return this.openGenericConfirmDialog('Form is not valid, lost the changes and change the tab?', null, false);
    } else {
      //Persist changes if form is valid
      this.onSubmit();
    }
    return of(true);
  }

  protected openGenericConfirmDialog(message: string, textButtonAccept: string | null, showNoButton: boolean = true): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept, showNoButton }
    });

    return dialogRef.afterClosed();
  }

  protected formatDateString(dateString: string | undefined): string | null {
    if (dateString) {
      const date = new Date(dateString);
      return this.datePipe.transform(date, 'yyyy-MM-dd');
    }
    return null;
  }
  protected formatDateStringToUniversal(dateString: string | undefined): string | undefined {
    if (dateString && dateString !== '') {
      const date = new Date(dateString);
      return this.datePipe.transform(date, 'yyyy-MM-dd') + 'T00:00:00.0000000Z';
    }
    return undefined;
  }
  protected getFormGroup(control: any): FormGroup {
    return control as FormGroup;
  }

  protected canDeactivateBase(isValid: boolean, isEnabled: boolean): Observable<boolean> {
    if (isEnabled)
      return this.openConfirmDialog(isValid);
    return of(true);
  }
  private callAPI() {
    let modifications: TabType[] = [];
    if (this._formStatuses) {
      this._formStatuses?.forEach((value, key) => {
        if (value) {
          modifications.push(key);
        }
      });
    }
    if (modifications.length === 0) {
      this.openDialog(`No changes are detected`);
    } else {
      if (this.campaignDetailResolved && this.campaignDetailResolved.campaignModificationEntity && this.campaignDetailResolved.campaignDetail) {
        const currentDataToSave = this.campaignDetailResolved.campaignModificationEntity;
        const campaign = this.campaignDetailResolved.campaignDetail;

        if(campaign.draft ||
          campaign.campaignStatus === CarStatusTypes[CarStatusTypes.Published]) {
          this.ProcessPublishedCampaign(currentDataToSave, campaign, modifications);
        }
        else if (campaign.campaignStatus === CarStatusTypes[CarStatusTypes.Created]) {
          if(campaign.campaignMarketplaces?.every(cm => cm.status === "UpdatingCampaign"))
            this.ProcessPublishedCampaign(currentDataToSave, campaign, modifications);
          else
            this.openDialog('Wrong status to process the modification.');
        }
        else if (campaign.campaignStatus === CarStatusTypes[CarStatusTypes.PublishingError]) {
          this.ProcessPublishingErrorCampaign(currentDataToSave, campaign);
        }
        else {
          this.openDialog('Wrong status to process the modification.');
        }
      }
    }
  }

  private ProcessPublishedCampaign(currentDataToSave: CampaignModificationEntity, campaign: CampaignDetail, modifications: TabType[]) {
    let campaignEdit = this.campaignModificationMapperService.mapDataToCampaignEdit(currentDataToSave, campaign);
    if (campaignEdit && currentDataToSave?.images) {
      this.subModify = this.campaignModificationService.updateCampaignAllInfo(campaignEdit,
        [...currentDataToSave.leasingPrices ?? []],
        [...currentDataToSave.loanPrices ?? []],
        [...currentDataToSave.salePrices ?? []],
        [...currentDataToSave.images ?? []],
        modifications).subscribe(
          {
            next: (data: { campaign: any; images: any; lease: any; sale: any; loan: any; } | EntityTrackerError) => {
              if ('campaign' in data && 'images' in data && 'lease' in data && 'sale' in data && 'loan' in data) {
                if (data.campaign.status == EnumStatusApiCall.OK &&
                  data.images.status == EnumStatusApiCall.OK &&
                  data.lease.status == EnumStatusApiCall.OK &&
                  data.sale.status == EnumStatusApiCall.OK &&
                  data.loan.status == EnumStatusApiCall.OK) {
                  this.onSaveComplete();
                }
              }
              this.resetCalls(data);
              this.openResumeCallApiDialog(data);
              if (this.campaignDetailResolved && this.campaignDetailResolved.campaignModificationEntity && this.campaignDetailResolved.campaignDetail) {
                //Persist changes to campaignDetail
                this.campaignModificationMapperService.mapCampaignModificationEntityToCampaignDetail(this.campaignDetailResolved.campaignModificationEntity, this.campaignDetailResolved.campaignDetail);
              }
            },
            error: (error: EntityTrackerError) => this.onSaveErrorSummary(error)
          }
        );
    }
    else {
      this.openDialog('No data to store. Ask support for assistance');
    }
  }

  private ProcessPublishingErrorCampaign(currentDataToSave: CampaignModificationEntity, campaign: CampaignDetail) {
    let campaignCreation = this.campaignModificationMapperService.mapDataToCampaignCreation(currentDataToSave, campaign);

    if (campaignCreation) {
      this.subModify = this.campaignModificationService.updateCampaignDetail(campaignCreation).subscribe(
        {
          next: (data: any | EntityTrackerError) => {
            const responseData = { campaign: data };

            if (data.status === EnumStatusApiCall[EnumStatusApiCall.OK]) {
              this.onSaveComplete();
            }

            this.resetCalls(responseData);
            this.openResumeCallApiDialog(responseData);
            if (this.campaignDetailResolved && this.campaignDetailResolved.campaignModificationEntity && this.campaignDetailResolved.campaignDetail) {
              //Persist changes to campaignDetail
              this.campaignModificationMapperService.mapCampaignModificationEntityToCampaignDetail(this.campaignDetailResolved.campaignModificationEntity, this.campaignDetailResolved.campaignDetail);
            }
          },
          error: (error: EntityTrackerError) => this.onSaveErrorSummary(error)
        }
      );
    }
    else {
      this.openDialog('No data to store. Ask support for assistance');
    }
  }

  //If error code is 409 -> read message and show a different modal
  onSaveErrorSummary(error: EntityTrackerError): void {
    const errorDict: { [key: string]: string[] } = {};
    if (error.errorNumber === 409) {
      let originalError = error.friendlyMessage;
      console.log(originalError);
      if (originalError) {
        let jsonObject = JSON.parse(originalError);
        if (jsonObject && typeof jsonObject === 'object') {
          for (const [field, errors] of Object.entries(jsonObject)) {
            if (Array.isArray(errors)) {
              errorDict[field] = errors;
            }
            else if (typeof errors === 'string') {
              errorDict[field] = [errors];
            }
          }
          this.openDialogSummary(errorDict);
        }
        else {
          console.log(originalError);
          this.onSaveError(error);
        }
      }
      else {
        console.log(originalError);
        this.onSaveError(error);
      }
    }
    else {
      //Generic management
      this.onSaveError(error);
    }
  }
  protected openDialogSummary(errors: { [key: string]: string[] }): MatDialogRef<ConfirmDialogSummaryComponent, any> {
    var dialogRef = this.dialog.open(ConfirmDialogSummaryComponent, {
      data: { title: "Errors returned by API", errors: errors }
    });
    return dialogRef;
  }
  onSaveComplete() {
    this.openDialog(`Information stored correctly`);
  }

  private openResumeCallApiDialog(dataFromApi: any): void {
    const resumeEntity = new ResumeApiCallsDialogEntity();

    resumeEntity.title = 'Responses returned from API';
    resumeEntity.details = Object.keys(dataFromApi).map((key) => ({
      service: key,
      status: dataFromApi[key].status as EnumStatusApiCall,
      message: (dataFromApi[key].status as EnumStatusApiCall)==EnumStatusApiCall.KO ? this.parseModelStateErrors(dataFromApi[key].message) : dataFromApi[key].message,
    }));

    this.dialog.open(ResumeApiCallsDialogComponent, {
      data: resumeEntity
    });
  }

  private resetCalls(dataFromApi: any): void {
    let thereIssomeKo = false;

    Object.entries(dataFromApi).forEach(([key, value]) => {
      const apiDetail = value as apiCallDetail;

      if (apiDetail.status !== EnumStatusApiCall.KO) {
        switch (key) {
          case 'campaign':
            this.campaignModificationFormStatusService.setFormStatuses(TabType.Metadata, false);
            break;
          case 'lease':
            this.campaignModificationFormStatusService.setFormStatuses(TabType.LeasingPrices, false);
            break;
          case 'sale':
            this.campaignModificationFormStatusService.setFormStatuses(TabType.SalePrices, false);
            break;
          case 'loan':
            this.campaignModificationFormStatusService.setFormStatuses(TabType.LoanPrices, false);
            break;
          case 'images':
            this.campaignModificationFormStatusService.setFormStatuses(TabType.Images, false);
            break;
        }
      }
      else
        thereIssomeKo = true;
    });

    if (!thereIssomeKo)
      this.campaignModificationFormStatusService.resetFormStatuses();
  }
  protected hasModificationPermission(): boolean {
    return this.authService.hasModificationPermission();
  }

}

import { MatDialog, MatDialogRef } from "@angular/material/dialog";
import { EntityTrackerError } from "./entityTrackerError";
import { SimpleDialogComponent } from "../shared/simple-dialog/simple-dialog.component";
import { Directive } from "@angular/core";

@Directive()
export class ComponentBase
{
    constructor(public dialog: MatDialog)
    {
        
    }

    protected onSaveError(error: EntityTrackerError): void {
        this.openDialog(error?.friendlyMessage??(error?.message??'Some error'));
    }
      
    protected openDialog(message: string): MatDialogRef<SimpleDialogComponent,any> {
        var dialogRef = this.dialog.open(SimpleDialogComponent, {
            data: message
        });
        return dialogRef;
    }

    protected parseModelStateErrors(messageError: string): string{
        let tabulatedError = "";
        let parsedError = JSON.parse(JSON.parse(messageError??'Some error'));
        for(const key in parsedError){
            tabulatedError+=`${key}: \n`;
            if(Array.isArray(parsedError[key])){
                parsedError[key].forEach((err: string)=> {
                    tabulatedError+=` -   ${err} \n`;
                })
            }
        }
        return tabulatedError
    }
}


He cambiado mi componente para que en vez de ComponentBase herede de CampaignModificationSectionBase y no me hace los console.log 
console.log("initForm...");
console.log("loadInitialInformation...");
console.log("onSubmit...");

y además me arroja este error:

ngOnInit...
ERROR TypeError: Cannot read properties of undefined (reading 'valid')
    at NotesOrchestratorComponent.canDeactivate (c:\Projects\Omega-Console-Ang\src\app\campaign-modification\campaign-modification-sections\campaign-modification-section-base.ts:96:60)
    at canDeactivateGuard (c:\Projects\Omega-Console-Ang\src\app\campaign-modification\campaign-modification-sections\secondary-data.guard.ts:11:46)
    at c:\Projects\Omega-Console-Ang\node_modules\@angular\router\fesm2022\router.mjs:3483:60
    at runInInjectionContext (c:\Projects\Omega-Console-Ang\node_modules\@angular\core\fesm2022\core.mjs:3418:16)
    at c:\Projects\Omega-Console-Ang\node_modules\@angular\router\fesm2022\router.mjs:3483:36
    at Array.map (<anonymous>)
    at runCanDeactivate (c:\Projects\Omega-Console-Ang\node_modules\@angular\router\fesm2022\router.mjs:3478:52)
    at c:\Projects\Omega-Console-Ang\node_modules\@angular\router\fesm2022\router.mjs:3397:50
    at doInnerSub (c:\Projects\Omega-Console-Ang\node_modules\rxjs\dist\esm\internal\operators\mergeInternals.js:19:19)
    at outerNext (http://localhost:4200/vendor.js:7323:52) {stack: 'TypeError: Cannot read properties of undefine…ext (http://localhost:4200/vendor.js:7323:52)', message: "Cannot read properties of undefined (reading 'valid')"}
arg1: TypeError: Cannot read properties of undefined (reading 'valid')\n    at NotesOrchestratorComponent.canDeactivate (http://localhost:4200/src_app_campaign-modification_campaign-modification_module_ts.js:1019:89)\n    at canDeactivateGuard (http://localhost:4200/src_app_campaign-modification_campaign-modification_module_ts.js:3428:46)\n    at http://localhost:4200/vendor.js:116409:201\n    at runInInjectionContext (http://localhost:4200/vendor.js:46382:12)\n    at http://localhost:4200/vendor.js:116409:177\n    at Array.map (<anonymous>)\n    at runCanDeactivate (http://localhost:4200/vendor.js:116406:50)\n    at http://localhost:4200/vendor.js:116335:133\n    at doInnerSub (http://localhost:4200/vendor.js:7328:70)\n    at outerNext (http://localhost:4200/vendor.js:7323:52) {stack: 'TypeError: Cannot read properties of undefine…ext (http://localhost:4200/vendor.js:7323:52)', message: "Cannot read properties of undefined (reading 'valid')"}
handleError @ c:\Projects\Omega-Console-Ang\node_modules\@angular\core\fesm2022\core.mjs:7404:23
next @ c:\Projects\Omega-Console-Ang\node_modules\@angular\core\fesm2022\core.mjs:34036:38
next @ c:\Projects\Omega-Console-Ang\node_modules\rxjs\dist\esm\internal\Subscriber.js:91:33
_next @ c:\Projects\Omega-Console-Ang\node_modules\rxjs\dist\esm\internal\Subscriber.js:60:26
next @ c:\Projects\Omega-Console-Ang\node_modules\rxjs\dist\esm\internal\Subscriber.js:31:18
<anonymous> @ c:\Projects\Omega-Console-Ang\node_modules\rxjs\dist\esm\internal\Subject.js:34:30
errorContext @ c:\Projects\Omega-Console-Ang\node_modules\rxjs\dist\esm\internal\util\errorContext.js:19:9
next @ c:\Projects\Omega-Console-Ang\node_modules\rxjs\dist\esm\internal\Subject.js:27:21
emit @ c:\Projects\Omega-Console-Ang\node_modules\@angular\core\fesm2022\core.mjs:6789:19
<anonymous> @ c:\Projects\Omega-Console-Ang\node_modules\@angular\core\fesm2022\core.mjs:7288:55
invoke @ c:\Projects\Omega-Console-Ang\node_modules\zone.js\fesm2015\zone.js:369:28
run @ c:\Projects\Omega-Console-Ang\node_modules\zone.js\fesm2015\zone.js:111:43
runOutsideAngular @ c:\Projects\Omega-Console-Ang\node_modules\@angular\core\fesm2022\core.mjs:7142:28
onHandleError @ c:\Projects\Omega-Console-Ang\node_modules\@angular\core\fesm2022\core.mjs:7288:18
handleError @ c:\Projects\Omega-Console-Ang\node_modules\zone.js\fesm2015\zone.js:373:39
runGuarded @ c:\Projects\Omega-Console-Ang\node_modules\zone.js\fesm2015\zone.js:124:44
api.microtaskDrainDone @ c:\Projects\Omega-Console-Ang\node_modules\zone.js\fesm2015\zone.js:2325:47
drainMicroTaskQueue @ c:\Projects\Omega-Console-Ang\node_modules\zone.js\fesm2015\zone.js:588:18
invokeTask @ c:\Projects\Omega-Console-Ang\node_modules\zone.js\fesm2015\zone.js:487:21
invokeTask @ c:\Projects\Omega-Console-Ang\node_modules\zone.js\fesm2015\zone.js:1138:18
globalCallback @ c:\Projects\Omega-Console-Ang\node_modules\zone.js\fesm2015\zone.js:1169:29
globalZoneAwareCallback @ c:\Projects\Omega-Console-Ang\node_modules\zone.js\fesm2015\zone.js:1202:16

por qué?