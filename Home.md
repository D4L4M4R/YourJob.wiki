this.customAttributes.controls.forEach((control, index) => {
        const attributeName = control.get('attribute')?.value;
        const valueControl = control.get('value');
        
        if (valueControl?.errors) {
            console.log(`Errors in attribute '${attributeName}' (Index ${index}):`, valueControl.errors);
        }
    });