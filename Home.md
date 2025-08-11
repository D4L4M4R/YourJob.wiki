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
      if(this.parentForm)
      {
        this.sub2 = this.parentForm.statusChanges.subscribe(status => {
            this.markDirty(true);
            this.parentValid = this.parentForm.valid;
        });
      }
      this.subLoadInfoTrigger = this.campaignModificationService.loadInfoTrigger.subscribe(()=>{
        this.loadInitialInformation();
        });
    }
    override ngOnDestroy(): void {  
      super.ngOnDestroy();      
        if (this.sub2)
            this.sub2.unsubscribe();      
        if(this.subLoadInfoTrigger)
            this.subLoadInfoTrigger.unsubscribe();  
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
         {
            if(this.tabType==TabType.Notes)
                return of(true);
             return this.canDeactivateBase(this.parentForm.valid,this.parentForm.enabled);
         }
         else
            return of(true);
    }    

    protected checkManagementPolicy(){
        if(!this.hasModificationPermission())
            this.parentForm.disable();
    }
    
}