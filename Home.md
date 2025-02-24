private getCustomAttributesAsDetailArray(): CustomAttributeDetail[] {
    return this.customAttributes.controls.map(control => {
        return {
            key: control.get('attribute')?.value,
            value: control.get('value')?.value
        } as CustomAttributeDetail;
    });
}
