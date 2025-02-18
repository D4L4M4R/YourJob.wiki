export class MarketplaceMetadataComponent {
    selectedValue: string = '';
    enumOptions = Object.values(EnumMainData).sort((a, b) => a.localeCompare(b));
    customAttributes: FormArray;

    constructor(private fb: FormBuilder) {
        this.customAttributes = this.fb.array([]);
    }

    addValueToList(): void {
        if (this.selectedValue) {
            this.customAttributes.push(this.fb.group({
                attribute: [this.selectedValue]
            }));
            this.selectedValue = '';
        }
    }

    removeAttribute(index: number): void {
        this.customAttributes.removeAt(index);
    }
}
