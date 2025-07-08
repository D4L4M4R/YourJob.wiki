import { AbstractControl, ValidationErrors, ValidatorFn } from "@angular/forms";

export function yearValidator(): ValidatorFn {
    return (control: AbstractControl): ValidationErrors | null => {
        const value = control.value;
        if (value == null || value === '') return null;

        const isValidFormat = /^\d{4}$/.test(value);
        if (!isValidFormat)
            return { date: { valid: false, message: 'Year must be in format yyyy-MM-dd' } };

        var currentYear = new Date().getFullYear();
        if (value < 1900 || value > currentYear)
            return { date: { valid: false, message: 'Year must be greater than 1900 and less current one' } };
                
        return null;
    };
}

export function timeValidator(): ValidatorFn {
    return (control: AbstractControl): ValidationErrors | null => {
        const value = control.value;
        if (!value) {
          return null;
        }
    
        // Regex to validate HH:MM:SS format
        const timePattern = /^([01]\d|2[0-3]):([0-5]\d):([0-5]\d)$/;
    
        const isValid = timePattern.test(value);
        return isValid ? null : { invalidTimeFormat: true };
      };
}

export function dateValidator(): ValidatorFn {
    return (control: AbstractControl): ValidationErrors | null => {
        const value = control.value;
        if (value == null || value === '') return null;

        const isValidFormat = /^\d{4}-\d{2}-\d{2}$/.test(value);
        if (!isValidFormat)
            return { date: { valid: false, message: 'yyyy-MM-dd' } };

        const [year, month, day] = value.split('-').map(Number);
        var currentYear = new Date().getFullYear();
        if (year < 1900 || year > currentYear)
            return { date: { valid: false, message: 'Year must be greater than 1900 and less current one' } };
        if (month < 1 || month > 12)
            return { date: { valid: false, message: 'Month must be correct' } };

        const daysInMonth = new Date(year, month, 0).getDate();
        if (day < 1 || day > daysInMonth) {
            return { date: { valid: false, message: 'Day must be correct' } };
        }
        return null;
    };
}

export function yearOrYearRangeValidator(): ValidatorFn {
    return (control: AbstractControl): ValidationErrors | null => {
        const value = control.value;

        const yearRegex = /^\d{4}$/;
        const rangeRegex = /^\d{4}-\d{4}$/;

        if (!value) {
            return null;
        }

        if (yearRegex.test(value)) {
            return null;
        }

        if (rangeRegex.test(value)) {
            const [startYear, endYear] = value.split('-').map((yearStr: string) => parseInt(yearStr, 10));

            if (endYear < startYear) {
                return { dateOrRange: { valid: false, message: 'Second year cannot be earlier than first' } };
            }

            return null;
        }

        return { dateOrRange: { valid: false, message: 'Invalid year or year range format' } };
    }
}
