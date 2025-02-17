<mat-autocomplete #auto="matAutocomplete">
    <mat-option *ngFor="let option of Object.values(EnumMainData)" [value]="option" class="autocomplete-option">
        {{ MainDataMetadata.GetMetadata(option)?.description }}
    </mat-option>
</mat-autocomplete>