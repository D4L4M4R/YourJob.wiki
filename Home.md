public static getMetadata(field: EnumMainData): MainDataMetadata | null {
        return (this as any)[field] || null;
    }