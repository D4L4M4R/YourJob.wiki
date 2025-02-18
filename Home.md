<table class="table table-borderless">
    <tbody>
        <tr *ngFor="let control of customAttributes.controls; let i = index" [formGroup]="control">
            <td>
                <label>{{ control.get('attribute')?.value }}</label>
            </td>
            <td>
                <ng-container [ngSwitch]="getFieldType(control.get('attribute')?.value)">
                    <input *ngSwitchCase="'text'" type="text" class="form-control" formControlName="value">
                    <input *ngSwitchCase="'number'" type="number" class="form-control" formControlName="value">
                    <input *ngSwitchCase="'date'" type="date" class="form-control" formControlName="value">
                    <textarea *ngSwitchCase="'textarea'" class="form-control" formControlName="value"></textarea>
                    <input *ngSwitchDefault type="text" class="form-control" formControlName="value">
                </ng-container>
            </td>
            <td>
                <button type="button" class="btn btn-toolbar text-danger" (click)="removeAttribute(i)">
                    <span class="bi bi-x-square"></span>
                </button>
            </td>
        </tr>
    </tbody>
</table>





getFieldType(attribute: string): string {
    const metadata = MainDataMetadata[attribute as EnumMainData];
    return metadata?.type || 'text'; // Si no hay tipo definido, usa 'text' por defecto
}
