getEnumKeyByValue(value: string): string | undefined {
    return Object.keys(EnumMainData).find(key => EnumMainData[key as keyof typeof EnumMainData] === value);
}


const key = this.getEnumKeyByValue("bodyStyle");
console.log(key); // Devolverá "BodyStyle"
