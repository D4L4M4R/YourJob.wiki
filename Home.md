searchControl = new FormControl('');

ngOnInit(): void {
    this.enumOptions = Object.values(EnumMainData).sort((a, b) => a.localeCompare(b));
    this.filteredOptions = [...this.enumOptions];

    this.searchControl.valueChanges.subscribe(value => {
        this.filterOptions(value);
    });
}

filterOptions(value: string): void {
    this.filteredOptions = value
        ? this.enumOptions.filter(option => option.toLowerCase().includes(value.toLowerCase()))
        : [...this.enumOptions];
}


<input type="text"
       class="form-control autocomplete-input"
       matInput
       [formControl]="searchControl"
       [matAutocomplete]="auto">

<mat-autocomplete #auto="matAutocomplete">
    <mat-option *ngFor="let option of filteredOptions"
                [value]="option"
                class="autocomplete-option">
        {{ option }}
    </mat-option>
</mat-autocomplete>
