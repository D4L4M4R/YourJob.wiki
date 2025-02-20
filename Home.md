    it('should not add a value if metadata is not found', () => {
        component.addElementToEditList('NonExistentKey', '');
        expect(component.customAttributes.length).toBe(0);
    });

Property 'addElementToEditList' is private and only accessible within class 'MarketplaceMetadataComponent'.ts(2341)