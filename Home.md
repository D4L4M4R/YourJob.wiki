public static getMetadata(attribute: string): MainDataMetadata | null {
    // Convertimos los valores de EnumMainData a las claves en MainDataMetadata
    const keyFromEnum = Object.entries(EnumMainData).find(
        ([enumKey, enumValue]) => enumValue.toLowerCase() === attribute.toLowerCase()
    )?.[0];

    if (!keyFromEnum) return null;

    return (MainDataMetadata as any)[keyFromEnum] || null;
}
