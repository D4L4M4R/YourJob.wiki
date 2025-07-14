Ahora tengo que cubrir este componente:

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


Hazme los tests