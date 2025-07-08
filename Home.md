import { AbstractControl,ValidationErrors,ValidatorFn } from "@angular/forms"
 
export function decimalValidator(integer:boolean = false) : ValidatorFn {
    return (control:AbstractControl): ValidationErrors | null => {
        const value = control.value;
        if(value == null || value ==='') return null;
        Iif(integer){
            const isValid = /^\d+$/.test(value);
            return isValid ? null : {decimal: {valid:false, message: 'Value with no decimal places'}};
        }
        else {
            const isValid = /^\d+(\.\d{1,2})?$/.test(value);
            return isValid ? null : {decimal: {valid:false, message: 'Value can have up to 2 decimal places'}};
        }
    };
}