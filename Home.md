Cómo puedo en Angular, añadir una comprobación a esto para que si es el valor "CustomAttributes", le ponga un asterisco por delante al option?

            <select class="form-control"
                    id="{{'name' + i}}"
                    formControlName="name">
                <option [ngValue]="null">-- Select --</option>
                <option *ngFor="let option of restrictionsOptions"
                        [value]="option.key">
                    {{ friendlyRestrictionNames[option.key] }}
                </option>
            </select>