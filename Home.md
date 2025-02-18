sendToApi(): void {
        const dictionary: Record<string, string> = {};
        this.customAttributes.controls.forEach(control => {
            dictionary[control.get('attribute')?.value] = control.get('value')?.value;
        });
        console.log('Sending to API:', dictionary);
    }