import { AbstractControl,ValidationErrors,ValidatorFn } from "@angular/forms"

export function commaValidator() : ValidatorFn {
    return (control:AbstractControl): ValidationErrors | null => {
        const value = control.value;
        if(value == null || value ==='') return null;
        if(value.includes(','))
            return {comma: {valid:false, message: "Value can not include ','"}};
        return null;
    };
}


