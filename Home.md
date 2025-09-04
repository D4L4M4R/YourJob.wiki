import { Component, OnDestroy, OnInit } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { Subscription } from 'rxjs';
import { MasterDataManagementService } from './masterData-management.service';
import { FieldType } from 'src/app/enums/enumFieldType';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { ComponentBase } from 'src/app/core/componentBase';
import { MasterData, TenantCreateFields, TenantCreateViewModel } from '../masterData';
import { ActivatedRoute, Router } from '@angular/router';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';

@Component({
  selector: 'pm-create-masterData',
  templateUrl: './create-masterData.component.html',
})

export class CreateMasterDataComponent extends ComponentBase implements OnInit, OnDestroy {

  sub: Subscription | undefined;
  createSub: Subscription | undefined;
  tenantCreateViewModel: TenantCreateViewModel = new TenantCreateViewModel();
  masterDataForm!: FormGroup;

  constructor(dialog: MatDialog,
    private masterDataManagementService: MasterDataManagementService,
    private route: ActivatedRoute,
    private router: Router,
    private fb: FormBuilder) {
    super(dialog);
  }

  ngOnInit(): void {

    let fieldType: string = this.route.snapshot.params['fieldType'];
    let originTenant: string = this.route.snapshot.params['originTenant'];
    let destinationTenant: string = this.route.snapshot.params['destinationTenant'];

    this.masterDataForm = this.fb.group(
      {
        tenantName: ['', Validators.required],
        fields: this.fb.array([this.buildFields()]),
      }
    );

    let tenant = this.route.snapshot.paramMap.get('tenant');
    let withValue = JSON.parse(this.route.snapshot.paramMap.get('withValue')!);

    if (tenant == "New tenant with no fields") {
      let tenantCreateFields = new TenantCreateFields();
      tenantCreateFields.field = FieldType[FieldType.acceleration_unit_of_measure];
      this.tenantCreateViewModel.tenantFields.push(tenantCreateFields);

      this.resetForm();
    }
    else if (tenant == "New tenant") {
      let fieldTypes = Object.values(FieldType).filter((f) => isNaN(Number(f))).sort();
      fieldTypes.forEach(element => {
        let tenantCreateFields = new TenantCreateFields();
        tenantCreateFields.field = element.toString();
        this.tenantCreateViewModel.tenantFields.push(tenantCreateFields);
      });

      this.resetForm();
    }
    else if (tenant != undefined) {
      this.sub = this.masterDataManagementService.getMasterData(tenant, "", "").subscribe(
        {
          next: masterDataList => {
            if (masterDataList instanceof EntityTrackerError) {
              var error = <EntityTrackerError>masterDataList;
              this.openDialog(error.friendlyMessage ?? 'Some error');
            }
            else {
              masterDataList.forEach(element => {
                let tenantCreateFields = new TenantCreateFields();
                tenantCreateFields.field = element.field as unknown as keyof typeof FieldType;
                tenantCreateFields.code = element.code;
                tenantCreateFields.value = withValue ? element.value : "";
                this.tenantCreateViewModel.tenantFields.push(tenantCreateFields);
              });

              this.resetForm();
            }
          },
          error: (error: EntityTrackerError) => this.onSaveError(error)
        }
      )
    }
  }

  private resetForm() {
    this.masterDataForm.reset({
      tenant: "",
    });
    this.masterDataForm.setControl('fields', this.fb.array(this.buildFieldsForMasterData(this.tenantCreateViewModel.tenantFields)));
  }

  buildFields(field: string = '', code: string = '', value: string = ''): FormGroup {
    return this.fb.group({
      field: [field, Validators.required],
      code: [code, Validators.required],
      value: [value, Validators.required]
    });
  }

  addField(): void {
    this.masterDataFields.push(this.buildFields());
  }

  onFieldDeleted(index: number) {
    this.removeField(index);
  }

  private removeField(index: number): void {
    this.masterDataFields.removeAt(index);
  }

  get masterDataFields(): FormArray {
    return this.masterDataForm.get('fields') as FormArray;
  }

  getFormGroup(control: any): FormGroup {
    return control as FormGroup;
  }

  buildFieldsForMasterData(fields: TenantCreateFields[]): FormGroup[] {
    let formGroups: FormGroup[] = [];
    if (fields) {
      fields.forEach(element => {
        formGroups.push(this.buildFields(element.field, element.code, element.value));
      });
    };
    return formGroups;
  }

  onSubmit() {
    if (this.masterDataForm.valid) {
      let newMasterDataTenantModel: MasterData[] = [];

      let fields = this.masterDataForm.value['fields'];
      if (fields) {
        fields.forEach((element: { field: string; code: string, value: string; }) => {
          let masterData = new MasterData();
          masterData.code = element.code;
          masterData.field = element.field;
          masterData.value = element.value;
          masterData.tenant = this.masterDataForm.value['tenantName'];

          newMasterDataTenantModel.push(masterData);
        });
      }
      this.createSub = this.masterDataManagementService.createMasterData(newMasterDataTenantModel).subscribe(() => {
        this.openDialog('Tenant created');
        this.router.navigate(['masterDataManagement/'])
      }
      );

    }
    else {
      this.openDialog('All parameters are required');
    }
  }

  backToList(){
    this.router.navigate(['masterDataManagement/'],
    {
        queryParamsHandling: "preserve"
    });
  }

  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.createSub)
      this.createSub.unsubscribe();
  }
}