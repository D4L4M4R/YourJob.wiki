import { MainDataMetadata } from 'src/app/enums/enumMetadata';

describe('MainDataMetadata', () => {

    it('should return metadata for a valid attribute', () => {
        const metadata = MainDataMetadata.getMetadata('Title');
        expect(metadata?.description).toBe('Title');
        expect(metadata?.type).toBe('string');
    });

    it('should return null for an invalid attribute', () => {
        const metadata = MainDataMetadata.getMetadata('NonExistentKey');
        expect(metadata).toBeNull();
    });

    it('should return default validators with required true if not specified', () => {
        const metadata = MainDataMetadata.getMetadata('Description');
        expect(metadata?.validators?.required).toBeTrue();
    });

    it('should handle min and max validators correctly', () => {
        const metadata = MainDataMetadata.getMetadata('Vat');
        expect(metadata?.validators?.min).toBe(0);
        expect(metadata?.validators?.max).toBe(100);
    });
});
