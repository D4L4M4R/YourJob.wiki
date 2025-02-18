public static getMetadata(field: string): MainDataMetadata | null {
    // Buscar en EnumMainData la clave correspondiente al valor dado
    const keyFromEnum = Object.entries(EnumMainData).find(
        ([enumKey, enumValue]) => enumValue.toLowerCase() === field.toLowerCase()
    )?.[0];

    if (!keyFromEnum) return null;

    // Devolver la metadata correspondiente a la clave obtenida
    return (this as any)[keyFromEnum] || null;
}


const metadata = MainDataMetadata.getMetadata(this.selectedValue);
if (!metadata) return; // ✅ Ahora siempre buscará correctamente
