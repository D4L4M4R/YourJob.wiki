    <div *ngIf="control.get('value')?.invalid && control.get('value')?.touched" class="text-danger">
        <small *ngIf="control.get('value')?.errors?.['required']">This field is required.</small>
        <small *ngIf="control.get('value')?.errors?.['min']">Minimum value: {{ getMetadata(control.get('attribute')?.value)?.validators.min }}</small>
        <small *ngIf="control.get('value')?.errors?.['max']">Maximum value: {{ getMetadata(control.get('attribute')?.value)?.validators.max }}</small>
        <small *ngIf="control.get('value')?.errors?.['pattern']">Invalid format.</small>
    </div>


getMetadata(attribute: string): MainDataMetadata | null {
    return MainDataMetadata.getMetadata(attribute as EnumMainData);
}