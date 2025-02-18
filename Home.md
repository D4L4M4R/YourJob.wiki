addValueToList(): void {
    if (this.selectedValue) {
        const metadata = MainDataMetadata.getMetadata(this.selectedValue);
        if (!metadata) return; // No añadir si el atributo no está en el enum

        const exists = this.customAttributes.controls.some(control => control.get('attribute')?.value === this.selectedValue);
        if (exists) {
            this.duplicateMessage = `This attribute '${this.selectedValue}' is already in the list.`;
        } else {
            this.duplicateMessage = '';
            const validators = [];
            if (metadata.validators.required) validators.push(Validators.required);
            if (metadata.validators.min !== undefined) validators.push(Validators.min(metadata.validators.min));
            if (metadata.validators.max !== undefined) validators.push(Validators.max(metadata.validators.max));
            if (metadata.validators.pattern) validators.push(Validators.pattern(metadata.validators.pattern));

            this.customAttributes.push(this.fb.group({ attribute: [this.selectedValue], value: ['', validators] }));

            // FORZAR DETECCIÓN DE CAMBIOS
            this.customAttributes = this.fb.array([...this.customAttributes.controls]);

            this.selectedValue = '';
        }
    }
}
