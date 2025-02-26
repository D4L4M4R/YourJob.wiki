export function areCustomAttributeDetailsEqual(
  array1: CustomAttributeDetail[] | undefined, 
  array2: CustomAttributeDetail[] | undefined
): boolean {
    if (!array1 || !array2) return false;
    if (array1.length !== array2.length) return false;

    // Ordenar ambos arrays por la propiedad 'key'
    const sortedArray1 = [...array1].sort((a, b) => (a.key ?? '').localeCompare(b.key ?? ''));
    const sortedArray2 = [...array2].sort((a, b) => (a.key ?? '').localeCompare(b.key ?? ''));

    // Comparar cada elemento del array
    return sortedArray1.every((item, index) => 
        item.key === sortedArray2[index].key &&
        item.value === sortedArray2[index].value
    );
}
