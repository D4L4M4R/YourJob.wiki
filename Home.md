if (metadata.validators.maxLength !== undefined) validators.push(Validators.maxLength(metadata.validators.maxLength));


    constructor(
        public description: string,
        public type: 'string' | 'number' | 'date' | 'textarea',
        public validators: { 
            required?: boolean; 
            min?: number; 
            max?: number; 
            minLength?: number; 
            maxLength?: number; 
            pattern?: RegExp 
        } = { required: true }
    ) { }

    public static Title: MainDataMetadata = new MainDataMetadata("Title", "string", { maxLength: 200 });
    public static Description: MainDataMetadata = new MainDataMetadata("Description", "textarea", { maxLength: 2000 });


                                                        <div *ngIf="control.get('value')?.invalid && control.get('value')?.touched"
                                                             class="text-danger">
                                                             EL CAMPO TIENE UN ERROR
                                                            <small
                                                                   *ngIf="control.get('value')?.errors?.['required']">This
                                                                field is required.</small>
                                                            <small *ngIf="control.get('value')?.errors?.['min']">Minimum
                                                                value: {{ metadata.validators.min }}</small>
                                                            <small *ngIf="control.get('value')?.errors?.['max']">Maximum
                                                                value: {{ metadata.validators.max }}</small>
                                                            <small *ngIf="control.get('value')?.errors?.['minLength']">Minimum
                                                                Length: {{ metadata.validators.minLength }}</small>
                                                            <small *ngIf="control.get('value')?.errors?.['maxLength']">Maximum
                                                                Length: {{ metadata.validators.maxLength }}</small>
                                                            <small
                                                                   *ngIf="control.get('value')?.errors?.['pattern']">Invalid
                                                                format.</small>
                                                        </div>