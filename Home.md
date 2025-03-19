import { AbstractControl, FormArray, ValidationErrors, ValidatorFn } from '@angular/forms';

export function uniqueNameValidator(fields: string[]): ValidatorFn {
    return (control: AbstractControl): ValidationErrors | null => {
        const formArray = control as FormArray;
        if (!formArray || !formArray.controls || !Array.isArray(formArray.controls)) {
            return null;
        }

        let hasDuplicates = false;

        fields.forEach(field => {
            const values = new Map<string, number[]>();

            formArray.controls.forEach((group, index) => {
                const fieldValue = group.get(field)?.value?.trim();
                if (fieldValue) {
                    if (!values.has(fieldValue)) {
                        values.set(fieldValue, []);
                    }
                    values.get(fieldValue)?.push(index);
                }
            });

            values.forEach((indices) => {
                if (indices.length > 1) {
                    hasDuplicates = true;
                    indices.forEach(index => {
                        const control = formArray.controls[index].get(field);
                        if (control) {
                            control.setErrors({ duplicate: true });
                        }
                    });
                }
            });
        });

        return hasDuplicates ? { uniqueNameValidator: { valid: false, message: `Value must be unique` } } : null;
    };
}
