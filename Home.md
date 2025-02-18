public static getMetadata(field: EnumMainData): MainDataMetadata | null {
        return (this as any)[field] || null;
    }





loadInitialData(): void {
    this.initialData = {
        Title: "Sample Title",
        Year: "2023",
        Currency: "USD"
    };
    
    Object.entries(this.initialData).forEach(([key, value]) => {
        const metadata = MainDataMetadata.getMetadata(key as EnumMainData); // Usamos el método estático
        const validators = [];
        
        if (metadata?.validators.required) validators.push(Validators.required);
        if (metadata?.validators.min !== undefined) validators.push(Validators.min(metadata.validators.min));
        if (metadata?.validators.max !== undefined) validators.push(Validators.max(metadata.validators.max));
        if (metadata?.validators.pattern) validators.push(Validators.pattern(metadata.validators.pattern));
        
        this.customAttributes.push(this.fb.group({
            attribute: [key],
            value: [value, validators]
        }));
    });
}
