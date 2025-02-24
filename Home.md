        // Clonar los controles del FormArray
        const clonedControls = this.customAttributes.controls.map(control => this.fb.group(control.getRawValue()));

        // Crear un nuevo FormArray con los controles clonados
        const clonedFormArray = this.fb.array(clonedControls);

        // Asignar el FormArray clonado al mainForm
        this.mainForm.setControl('customAttributes', clonedFormArray);