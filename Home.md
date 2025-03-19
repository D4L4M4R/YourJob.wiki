import { AbstractControl, FormArray, ValidationErrors, ValidatorFn } from "@angular/forms";


export function uniqueNameValidator(fields: string[]): ValidatorFn {
    return (control: AbstractControl): ValidationErrors | null => {
        const formArray = control as FormArray;
        const duplicatedFields: string[] = [];
        if (formArray) {
            fields.forEach(field => {
                const values = formArray.controls.map(group => group.get(field)?.value).filter(value => value != undefined && value!=='' && value!=='0');
                const isNotValid = values.some((value, index) => values.indexOf(value) !==index);
                if(isNotValid) {
                    duplicatedFields.push(field);
                }
            });            
            if (duplicatedFields.length>0) {
                return { uniqueNameValidator: { valid: false, message: `Value of ${duplicatedFields.join(', ')} must be unique` } };
            }
        }
        return null;
    };
}