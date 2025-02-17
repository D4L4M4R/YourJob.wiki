enumOptions = Object.values(EnumMainData); // Extraer los valores del enum
  metadata = MainDataMetadata; // Acceder a los metadatos para obtener las descripciones


<mat-form-field>
    <input type="text" matInput [matAutocomplete]="auto" placeholder="Selecciona una opción">
    <mat-autocomplete #auto="matAutocomplete">
        <mat-option *ngFor="let option of enumOptions" [value]="option" class="autocomplete-option">
            {{ metadata.GetMetadata(option)?.description || option }}
        </mat-option>
    </mat-autocomplete>
</mat-form-field>
