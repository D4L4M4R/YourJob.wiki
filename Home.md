addValueToList(): void {
        if (this.selectedValue) {
            const exists = this.customAttributes.controls.some(control => control.get('attribute')?.value === this.selectedValue);
            if (exists) {
                this.duplicateMessage = 'This attribute is already in the list.';
            } else {
                this.duplicateMessage = '';
                this.customAttributes.push(this.fb.group({ attribute: [this.selectedValue] }));
                this.selectedValue = '';
            }
        }
    }