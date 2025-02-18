getMetadata(attribute: string): MainDataMetadata | null {
    const formattedKey = Object.keys(MainDataMetadata).find(
        key => key.toLowerCase() === attribute.toLowerCase()
    );

    return formattedKey ? (MainDataMetadata as any)[formattedKey] : null;
}
