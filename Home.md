El problema es que aunque llame a loadInitialInformation no refresca los componentes porque estos están escuchando a this.route.parent!.data:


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
  subRefresh: Subscription | undefined;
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

    this.subRefresh = this.campaignModificationFormStatusService.refresh$.subscribe(() => {
      console.log('refrescando que es gerundio');
      this.loadInitialInformation();
      this.markPristine(false);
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
    if (this.subRefresh)
      this.subRefresh.unsubscribe();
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

        if (campaign.draft ||
          campaign.campaignStatus === CarStatusTypes[CarStatusTypes.Published]) {
          this.ProcessPublishedCampaign(currentDataToSave, campaign, modifications);
        }
        else if (campaign.campaignStatus === CarStatusTypes[CarStatusTypes.Created]) {
          if (campaign.campaignMarketplaces?.every(cm => cm.status === "UpdatingCampaign"))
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
      message: (dataFromApi[key].status as EnumStatusApiCall) == EnumStatusApiCall.KO ? this.parseModelStateErrors(dataFromApi[key].message) : dataFromApi[key].message,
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