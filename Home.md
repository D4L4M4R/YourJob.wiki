<ng-container [formGroup]="formGroup">
    <td style="min-width: 300px;">
        <input class="form-control"
               type="text"
               formControlName="name"              
               data-val="true"
               data-val-required="Name is required"
               [ngClass]="{
                 'is-invalid': (formGroup.get('name')?.touched || formGroup.get('name')?.dirty) && !formGroup.get('name')?.valid,
                 'duplicate': formGroup.get('name')?.hasError('duplicate')
               }">
        <span class="invalid-feedback" *ngIf="formGroup.get('name')?.hasError('required')">
            <span>* Name is required</span>
        </span>
        <span class="invalid-feedback" *ngIf="formGroup.get('name')?.hasError('maxlength')">
            <span>* Maximum 300 characters allowed</span>
        </span>
        <span class="invalid-feedback" *ngIf="formGroup.get('name')?.hasError('duplicate')">
            <span>* Value of name must be unique</span>
        </span>
    </td>
    <td>
        <input class="form-control"               
               type="text"
               formControlName="category"
               [ngClass]="{
                 'is-invalid': (formGroup.get('category')?.touched || formGroup.get('category')?.dirty) && !formGroup.get('category')?.valid
               }">
        <span class="invalid-feedback" *ngIf="formGroup.get('category')?.hasError('maxlength')">
            <span>* Maximum 50 characters allowed</span>
        </span>
    </td>
    <td>
        <mat-slide-toggle formControlName="isAffectingPrice"></mat-slide-toggle>
    </td>
    <td>
        <mat-slide-toggle formControlName="isStandardEquipment"></mat-slide-toggle>
    </td>
    <td>
        <input class="form-control"
               type="text"              
               formControlName="uniqueId"
               [ngClass]="{
                 'is-invalid': (formGroup.get('uniqueId')?.touched || formGroup.get('uniqueId')?.dirty) && !formGroup.get('uniqueId')?.valid
               }">
        <span class="invalid-feedback" *ngIf="formGroup.get('uniqueId')?.hasError('maxlength')">
            <span>* Maximum 40 characters allowed</span>
        </span>
    </td>
    <td>
        <input class="form-control"
               type="text"               
               formControlName="parentUniqueId"
               [ngClass]="{
                 'is-invalid': (formGroup.get('parentUniqueId')?.touched || formGroup.get('parentUniqueId')?.dirty) && !formGroup.get('parentUniqueId')?.valid
               }">
        <span class="invalid-feedback" *ngIf="formGroup.get('parentUniqueId')?.hasError('maxlength')">
            <span>* Maximum 40 characters allowed</span>
        </span>
    </td>
    <td class="text-right" style="min-width: 80px;" *ngIf="!disabled">
        <a class="btnRemoveItem btn btn-block btn-sm btn-outline-danger"
            [ngClass]="{'disabled-link': disabled}"
           (click)="removeOption(i)">
            <i class="bi bi-dash-lg"></i>            
        </a>
    </td>
</ng-container>
