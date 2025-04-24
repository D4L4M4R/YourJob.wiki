getCustomAttributesList(): string[] {
  if (!this.marketplaceDelegation?.restrictions) return [];

  return this.marketplaceDelegation.restrictions
    .flatMap(r =>
      r.customAttributes
        ? r.customAttributes.split(',').map(attr => attr.trim()).filter(Boolean)
        : []
    );
}









<div class="col-md-12 mt-3"
     *ngIf="getCustomAttributesList().length > 0">
  <h4>Custom Attributes Keys</h4>
  <mat-chip-listbox aria-label="Custom Attributes Keys">
    <mat-chip-option *ngFor="let ca of getCustomAttributesList()">
      {{ ca }}
    </mat-chip-option>
  </mat-chip-listbox>
</div>

<div class="col-md-12 mt-3"
     *ngIf="getCustomAttributesList().length === 0">
  <label class="badge text-secondary">
    No custom attributes defined
  </label>
</div>
