                        <div class="col">
                            <div class="d-inline-block p-2">
                                <label>Search for an attribute to customize its value</label>
                                <input type="text"
                                       class="form-control autocomplete-input"
                                       matInput
                                       [matAutocomplete]="auto">
                                <mat-autocomplete #auto="matAutocomplete">
                                    <mat-option *ngFor="let option of enumOptions"
                                                [value]="option"
                                                class="autocomplete-option">
                                        {{option}}
                                    </mat-option>
                                </mat-autocomplete>
                            </div>
                            <div class="d-inline-block p-2">
                                <button class="btn btn-outline-primary"
                                        type="button">
                                    Add
                                </button>
                            </div>
                        </div>

  addValueToList(value: string): void {
    
  }