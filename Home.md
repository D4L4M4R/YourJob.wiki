El error ha sido mío. Era el componente equivocado. Prefiero que no hagas ningún test y me avises de que no existen las funciones a que te lo inventes y me confundas más.
Este es el componente:

import { Component, ElementRef, OnDestroy, OnInit, ViewChild } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { Subscription } from 'rxjs';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { MasterDataManagementService } from './masterData-management.service';
import { PolicyTypes } from 'src/app/core/common';
import { AuthService } from 'src/app/core/auth.service';
import { FieldType } from 'src/app/enums/enumFieldType';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { ComponentBase } from 'src/app/core/componentBase';
import { MasterDataManagementTenantModel, MasterDataViewModel } from '../masterData';
import { ActivatedRoute, Router } from '@angular/router';
import { OwnersService } from 'src/app/shared/owners/owners.service';
import { MarketplaceDelegationService } from 'src/app/marketplaceDelegations/marketplaceDelegation.service';
import { MarketplaceTypes } from 'src/app/enums/enumMarketplaceTypes';
import { CodeValueListItem } from 'src/app/model/selectListItem';
import saveAs from 'file-saver';
import { DatePipe } from '@angular/common';

@Component({
  selector: 'pm-masterData-management',
  templateUrl: './masterData-management.component.html',
})

export class MasterDataManagementComponent extends ComponentBase implements OnInit, OnDestroy {

  @ViewChild('closeModal') closeModal: ElementRef | undefined;
  @ViewChild('closeModalDelete') closeModalDelete: ElementRef | undefined;
  @ViewChild('closeModalUpload') closeModalUpload: ElementRef | undefined;
  @ViewChild('closeModalReport') closeModalReport: ElementRef | undefined;

  sub: Subscription | undefined;
  subTenants: Subscription | undefined;
  subReport: Subscription | undefined;
  ownersSub: Subscription | undefined;
  marketplaceDelegationsSub: Subscription | undefined;
  deleteSub: Subscription | undefined;
  policyTypesEnum = PolicyTypes;

  masterDataViewModelList: MasterDataViewModel[] = [];

  masterDataManagementForm!: FormGroup;
  fieldTypes = Object.values(FieldType).filter((f) => isNaN(Number(f))).sort();
  originTenants: CodeValueListItem[] = [];
  destinationTenants: CodeValueListItem[] = [];

  createTenantValue: string | undefined;
  withValue: boolean = false;

  uploadTenant: string | undefined;
  uploadFile: File | undefined;
  uploadDelete: Boolean = false;
  tenants: string[] | undefined;

  uploadDeleteFieldCheck: Boolean = false;
  uploadDeleteField: string | undefined;

  exportFieldType: string | undefined;

  deleteTenantModel: MasterDataManagementTenantModel = new MasterDataManagementTenantModel();

  constructor(dialog: MatDialog,

    private masterDataManagementService: MasterDataManagementService,
    private ownerService: OwnersService,
    private marketplaceDelegationService: MarketplaceDelegationService,
    private formBuilder: FormBuilder,
    private router: Router,
    private authService: AuthService,
    public datePipe: DatePipe,
    private route: ActivatedRoute) {
    super(dialog);
  }

  toggleUploadDelete() {
    console.log("uploadDelete: " + this.uploadDelete);
  }

  refreshReceived($event: any) {
    this.subscribeToSearch();
  }

  ngOnInit(): void {
    this.masterDataManagementForm = this.formBuilder.group(
      {
        fieldType: ['', [Validators.required]],
        originTenant: ['', [Validators.required]],
        destinationTenant: ['', [Validators.required]]
      }
    );

    let fieldType: string = this.route.snapshot.queryParams['fieldType'];
    if (fieldType == undefined)
      fieldType = '';
    let originTenant: string = this.route.snapshot.queryParams['originTenant'];
    if (originTenant == undefined)
      originTenant = '';
    let destinationTenant: string = this.route.snapshot.queryParams['destinationTenant'];
    if (destinationTenant == undefined)
      destinationTenant = '';

    this.masterDataManagementForm.reset({
      fieldType: fieldType,
      originTenant: originTenant,
      destinationTenant: destinationTenant,
    });

    this.subTenants = this.masterDataManagementService.getTenants$.subscribe(
      {
        next: (tenantsData) => {
          this.tenants = tenantsData;
          if (this.authService.isAdmin()) {
            this.fillTenantsAdmin(tenantsData);
          }
          else {
            this.fillTenantCommonUser(tenantsData);
          }
        },
        error: (error) => {
          this.openDialog(error.friendlyMessage ?? 'Some error');
        }
      }
    );

    this.masterDataManagementService.getTenantsChanged();

    this.subReport = this.masterDataManagementService.report$.subscribe(
      {
        next: (data) => {
          var date = Date.now();
          const blob = new Blob([data], { type: 'text/csv' });
          saveAs(blob, `${this.datePipe.transform(date, "yyyyMMdd")}_reportMasterData.csv`);
        },
        error: (error) => {
          let errorMessage = error.friendlyMessage ?? 'Some error';
          this.openDialog(errorMessage);
        }
      }
    );

    this.subscribeToSearch();
  }
  //fill tenants for common user, only owners where I have access in the origin
  private fillTenantCommonUser(tenantsData: string[]) {
    //owners where I have access
    this.ownersSub = this.ownerService.getOwners().subscribe({
      next: (owners) => {
        if (owners instanceof EntityTrackerError) {
          var error = <EntityTrackerError>owners;
          this.openDialog(error.friendlyMessage ?? 'Some error');
        }
        else {
          owners.forEach(element => {
            this.originTenants.push(new CodeValueListItem(element.code, element.name));
          });
        }
      }
    });
  }
  //Fill tenants for admin, the same for both
  private fillTenantsAdmin(tenantsData: string[]) {
    tenantsData = tenantsData.sort(function (a, b) {
      return a.toLowerCase().localeCompare(b.toLowerCase());
    });
    tenantsData.forEach(element => {
      this.originTenants.push(new CodeValueListItem(element, element));
      this.destinationTenants.push(new CodeValueListItem(element, element));
    });
    return tenantsData;
  }

  subscribeToSearch() {

    this.sub = this.masterDataManagementService.getMastersList(this.masterDataManagementForm.value['fieldType'], this.masterDataManagementForm.value['originTenant'], this.masterDataManagementForm.value['destinationTenant']).subscribe(
      {
        next: masterDataList => {
          if (masterDataList instanceof EntityTrackerError) {
            var error = <EntityTrackerError>masterDataList;
            this.masterDataViewModelList = [];
            this.openDialog(error.friendlyMessage ?? 'Some error');
          }
          else {
            this.masterDataViewModelList = <MasterDataViewModel[]>masterDataList;

            if (this.masterDataViewModelList) {
              this.masterDataViewModelList.forEach(element => {
                if (element.originValue != undefined)
                  element.originValues = element.originValue!.split(',');
                if (element.originValues != undefined && element.originValues.length == 1 && element.originValues[0] == "")
                  element.originValues = [];

                if (element.destinationValue != undefined)
                  element.destinationValues = element.destinationValue!.split(',');
                if (element.destinationValues != undefined && element.destinationValues.length == 1 && element.destinationValues[0] == "")
                  element.destinationValues = [];
              });
            }
          }
        }
      });
  }

  onPerformSearch() {
    if (this.masterDataManagementForm.valid) {
      this.masterDataManagementForm.markAsPristine();
      this.subscribeToSearch();
    }
  }
  onOriginTenantChanged($event: Event) {
    //If admin, the tenants are already filled
    if (!this.authService.isAdmin()) {
      var originTenant = this.masterDataManagementForm.value['originTenant'];
      this.destinationTenants = [];
      if (originTenant && this.tenants && this.tenants.length > 0 && this.tenants !== undefined) {
        this.marketplaceDelegationsSub = this.marketplaceDelegationService.getMarketplaceDelegationsByOwner(originTenant).subscribe({
          next: (marketplaceDelegations) => {
            if (marketplaceDelegations instanceof EntityTrackerError) {
              var error = <EntityTrackerError>marketplaceDelegations;
              this.openDialog(error.friendlyMessage ?? 'Some error');
            }
            else {
              marketplaceDelegations.forEach(element => {
                if (this.tenants!.includes(element.MarketplaceId) || this.tenants!.includes(element.MarketplaceId + "_" + originTenant)) {
                  if (element.MarketplaceId == MarketplaceTypes.Mock.toString()) {
                    element.MarketplaceId = element.MarketplaceId + "_" + originTenant;
                  }
                  this.destinationTenants.push(new CodeValueListItem(element.MarketplaceId, element.Name));
                }
              });
            }
          }
        })
      }
    }
  }
  authorize(policy: PolicyTypes): boolean {
    return this.authService.authorize(policy);
  }

  changeExportFieldType() {
    this.exportFieldType = this.masterDataManagementForm.value['fieldType'];
  }

  exportToExcel() {
    if (this.masterDataManagementForm.valid && this.masterDataViewModelList != null) {
      this.closeModalReport!.nativeElement.click();
      
      this.masterDataManagementService.reportRequested(this.masterDataManagementForm, this.exportFieldType);
    }
    else {
      this.openDialog("Search data to download report");
    }
  }

  createTenant() {
    if (this.createTenantValue != undefined) {
      this.closeModal!.nativeElement.click();
      this.router.navigate(['masterDataManagement/create', this.createTenantValue, this.withValue],
        {
          queryParams: {
            fieldType: this.masterDataManagementForm.value['fieldType'],
            originTenant: this.masterDataManagementForm.value['originTenant'],
            destinationTenant: this.masterDataManagementForm.value['destinationTenant']
          }
        });
    }
  }

  deleteTenant() {
    if (this.deleteTenantModel.tenant != undefined) {
      this.deleteSub = this.masterDataManagementService.deleteMasterData(this.deleteTenantModel)
        .subscribe(
          {
            next: (data) => {
              this.closeModalDelete!.nativeElement.click();
              this.openDialog("Deleted ok");
              this.subscribeToSearch();
            },
            error: (error) => {
              let errorMessage = error.friendlyMessage ?? 'Some error';
              this.closeModalDelete!.nativeElement.click();
              this.openDialog(errorMessage);
            }
          });
    }
  }

  handleFileInput(event: Event) {
    const element = event.currentTarget as HTMLInputElement;
    let fileList: FileList | null = element.files;
    this.uploadFile = fileList![0];
  }

  uploadMasterData() {
    this.masterDataManagementService.uploadFile(this.uploadTenant!, this.uploadFile!, this.uploadDelete, this.uploadDeleteField).subscribe(
      {
        next: (data) => {
          this.closeModalUpload!.nativeElement.click();
          this.openDialog("Uploaded ok");

        },
        error: (error) => {
          let errorMessage = error.friendlyMessage ?? 'Some error';
          this.closeModalUpload!.nativeElement.click();
          this.openDialog(errorMessage);
        }
      }
    )
  }

  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.subTenants)
      this.subTenants.unsubscribe();
    if (this.deleteSub)
      this.deleteSub.unsubscribe();
    if (this.ownersSub)
      this.ownersSub.unsubscribe();
    if (this.marketplaceDelegationsSub)
      this.marketplaceDelegationsSub.unsubscribe();
  }
}

Y estos son los tests que hay:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { ActivatedRoute } from '@angular/router';
import { of } from 'rxjs';
import { MasterDataManagementComponent } from './masterData-management.component';
import { MasterDataManagementService } from './masterData-management.service';
import { MasterDataViewModel } from '../masterData';
import { AuthService } from 'src/app/core/auth.service';
import { MarketplaceDelegationService } from 'src/app/marketplaceDelegations/marketplaceDelegation.service';
import { MarketplaceDelegation } from 'src/app/marketplaceDelegations/marketplace-delegation';
import { MarketplaceTypes } from 'src/app/enums/enumMarketplaceTypes';
import { OwnersService } from 'src/app/shared/owners/owners.service';
import { Owner } from 'src/app/shared/owners/owner';
import { ComponentTestBase } from 'src/app/testing/componentTestBase';
import { MockMasterDataComponent } from 'src/app/testing/mockComponents';

describe('MasterDataManagementComponent not admin', () => {
  let component: MasterDataManagementComponent;
  let fixture: ComponentFixture<MasterDataManagementComponent>;
  let mockService: jasmine.SpyObj<MasterDataManagementService>;
  let mockAuthService: jasmine.SpyObj<AuthService>;
  let mockMkService: jasmine.SpyObj<MarketplaceDelegationService>;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('MasterDataManagementService', ['getMasterData','createMasterData','getMastersList','getTenantsChanged']);
    mockAuthService = jasmine.createSpyObj('AuthService', ['isAdmin','authorize']);
    mockMkService = jasmine.createSpyObj('MarketplaceDelegationService', ['getMarketplaceDelegationsByOwner']);

    mockAuthService.isAdmin.and.returnValue(false); 
    mockService.getMastersList.and.returnValue(of([{originValue:"origin1", destinationValue:"value1"}] as MasterDataViewModel[])); 
    mockService.createMasterData.and.returnValue(of()); 
    mockService.getTenants$ = of(["value1","value2"]);
    mockService.report$ = of();
    mockMkService.getMarketplaceDelegationsByOwner.and.returnValue(of([{MarketplaceId:MarketplaceTypes.Mock.toString()}] as MarketplaceDelegation[])); 

    ComponentTestBase.configureTestingModule(
      //Declarations
      [MasterDataManagementComponent,MockMasterDataComponent],
      //Providers
      [
        { provide: MasterDataManagementService, useValue: mockService },
        { provide: MarketplaceDelegationService, useValue: mockMkService },
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            snapshot:{queryParams:{}}
          }
        }
      ]
    );      

    fixture = TestBed.createComponent(MasterDataManagementComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    component.toggleUploadDelete();
    component.refreshReceived({}as Event)
    expect(component).toBeTruthy();
  });  

  it('should onOriginTenantChanged', () => {
    component.masterDataManagementForm.value['originTenant']="ES";
    component.onOriginTenantChanged({} as Event);
    expect(component.masterDataViewModelList).not.toBeUndefined();
  });
});

describe('MasterDataManagementComponent beeing admin', () => {
  let component: MasterDataManagementComponent;
  let fixture: ComponentFixture<MasterDataManagementComponent>;
  let mockService: jasmine.SpyObj<MasterDataManagementService>;
  let mockAuthService: jasmine.SpyObj<AuthService>;
  let mockMkService: jasmine.SpyObj<MarketplaceDelegationService>;
let mockOwnersService: jasmine.SpyObj<OwnersService>;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('MasterDataManagementService', ['getMasterData','createMasterData','getMastersList','getTenantsChanged','deleteMasterData','uploadFile','reportRequested']);
    mockAuthService = jasmine.createSpyObj('AuthService', ['isAdmin','authorize']);
    mockMkService = jasmine.createSpyObj('MarketplaceDelegationService', ['getMarketplaceDelegationsByOwner']);
    mockOwnersService = jasmine.createSpyObj('OwnersService', ['getOwners']);
    mockAuthService.isAdmin.and.returnValue(true);
    mockService.getMastersList.and.returnValue(of([{originValue:"origin1", destinationValue:"value1"}] as MasterDataViewModel[])); 
    mockService.createMasterData.and.returnValue(of()); 
    mockService.deleteMasterData.and.returnValue(of()); 
    mockOwnersService.getOwners.and.returnValue(of([{code:"ES"}] as Owner[])); 
    mockService.getTenants$ = of(["value1","value2"]);
    mockService.report$ = of();
    mockService.uploadFile.and.returnValue(of());
    mockMkService.getMarketplaceDelegationsByOwner.and.returnValue(of([{MarketplaceId:MarketplaceTypes.Mock.toString()}] as MarketplaceDelegation[])); 

    ComponentTestBase.configureTestingModule(
      //Declarations
      [MasterDataManagementComponent,MockMasterDataComponent],
      //Providers
      [
        { provide: MasterDataManagementService, useValue: mockService },
        { provide: MarketplaceDelegationService, useValue: mockMkService },
        { provide: OwnersService, useValue: mockOwnersService },
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            snapshot:{queryParams:{}}
          }
        }
      ]
    );      

    fixture = TestBed.createComponent(MasterDataManagementComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    component.createTenant();
    component.deleteTenantModel.tenant = "ES";
    component.uploadMasterData();
    component.exportToExcel();
    expect(component).toBeTruthy();
  });  

  it('should onOriginTenantChanged', () => {
    component.masterDataManagementForm.value['originTenant']="ES";
    component.onOriginTenantChanged({} as Event);
    expect(component.masterDataViewModelList).not.toBeUndefined();
  });

  it('should onPerformSearch', () => {
    component.onPerformSearch();
    expect(component.masterDataViewModelList).not.toBeUndefined();
  });

  it('should deleteTenant', () => {
    component.deleteTenantModel.tenant = "ES"
    component.deleteTenant();
    expect(mockService.deleteMasterData).toHaveBeenCalled();
  });
});
