<td style="min-width: 300px;">
    <input class="form-control"
           type="text"
           formControlName="name"
           [ngClass]="{'is-invalid': (formGroup.get('name')?.touched || formGroup.get('name')?.dirty) && !formGroup.get('name')?.valid, 
                        'duplicate': formGroup.get('name')?.hasError('duplicate') }">
    <span class="invalid-feedback" *ngIf="formGroup.get('name')?.hasError('duplicate')">
        <span>* Value must be unique</span>
    </span>
</td>
