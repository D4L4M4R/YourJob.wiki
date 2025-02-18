<ng-container *ngFor="let control of customAttributes.controls; let i = index">
    <tr *ngIf="getMetadata(control.get('attribute')?.value) as metadata" [formGroup]="control">
        <td>
            <label>{{ control.get('attribute')?.value }}</label>
        </td>
        <td>
            <ng-container [ngSwitch]="metadata.type">
                <input *ngSwitchCase="'text'" type="text" class="form-control" formControlName="value">
                <input *ngSwitchCase="'number'" type="number" class="form-control" formControlName="value">
                <input *ngSwitchCase="'date'" type="date" class="form-control" formControlName="value">
                <textarea *ngSwitchCase="'textarea'" class="form-control" formControlName="value"></textarea>
                <input *ngSwitchDefault type="text" class="form-control" formControlName="value">
            </ng-container>
            
            <!-- Mensajes de error -->
            <div *ngIf="control.get('value')?.invalid && control.get('value')?.touched" class="text-danger">
                <small *ngIf="control.get('value')?.errors?.['required']">This field is required.</small>
                <small *ngIf="control.get('value')?.errors?.['min']">Minimum value: {{ metadata.validators?.min }}</small>
                <small *ngIf="control.get('value')?.errors?.['max']">Maximum value: {{ metadata.validators?.max }}</small>
                <small *ngIf="control.get('value')?.errors?.['pattern']">Invalid format.</small>
            </div>
        </td>
        <td>
            <button type="button" class="btn btn-toolbar text-danger" (click)="removeAttribute(i)">
                <span class="bi bi-x-square"></span>
            </button>
        </td>
    </tr>
</ng-container>
