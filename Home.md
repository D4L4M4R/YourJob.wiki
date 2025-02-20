import { ComponentFixture, TestBed } from '@angular/core/testing';
import { ReactiveFormsModule, FormsModule } from '@angular/forms';
import { MatDialogModule } from '@angular/material/dialog';
import { MarketplaceMetadataComponent } from './marketplace-metadata.component';
import { MainDataMetadata, EnumMetadata } from 'src/app/enums/enumMetadata';

describe('MarketplaceMetadataComponent', () => {
    let component: MarketplaceMetadataComponent;
    let fixture: ComponentFixture<MarketplaceMetadataComponent>;

    beforeEach(async () => {
        await TestBed.configureTestingModule({
            declarations: [MarketplaceMetadataComponent],
            imports: [ReactiveFormsModule, FormsModule, MatDialogModule]
        }).compileComponents();
    });

    beforeEach(() => {
        fixture = TestBed.createComponent(MarketplaceMetadataComponent);
        component = fixture.componentInstance;
        fixture.detectChanges();
    });

    it('should create the component', () => {
        expect(component).toBeTruthy();
    });

    it('should initialize enumOptions correctly', () => {
        expect(component.enumOptions).toContain('Title');
        expect(component.enumOptions).toContain('Description');
    });

    it('should add a valid value to the list', () => {
        component.searchControl.setValue('Title');
        component.addValueToList();
        expect(component.customAttributes.length).toBe(1);
        expect(component.customAttributes.at(0).get('attribute')?.value).toBe('Title');
    });

    it('should not add a duplicate value', () => {
        component.searchControl.setValue('Title');
        component.addValueToList();
        component.searchControl.setValue('Title');
        component.addValueToList();
        expect(component.customAttributes.length).toBe(1);
    });

    it('should validate required fields correctly', () => {
        component.addElementToEditList('Title', '');
        const control = component.customAttributes.at(0).get('value');
        control?.markAsTouched();
        fixture.detectChanges();
        expect(control?.errors?.['required']).toBeTruthy();
    });

    it('should validate max length correctly', () => {
        component.addElementToEditList('Title', 'A'.repeat(201));
        const control = component.customAttributes.at(0).get('value');
        control?.markAsTouched();
        fixture.detectChanges();
        expect(control?.errors?.['maxlength']).toBeTruthy();
    });

    it('should retrieve metadata correctly', () => {
        const metadata = component.getMetadata('Title');
        expect(metadata).toEqual(MainDataMetadata.Title);
    });

    it('should not add a value if metadata is not found', () => {
        component.addElementToEditList('NonExistentKey', '');
        expect(component.customAttributes.length).toBe(0);
    });

    it('should call API PUT method if there are attributes', () => {
        spyOn(console, 'log');
        component.addElementToEditList('Title', 'Sample Title');
        component.sendToApi();
        expect(console.log).toHaveBeenCalledWith('Call API PUT method.');
    });

    it('should call API DELETE method if there are no attributes', () => {
        spyOn(console, 'log');
        component.sendToApi();
        expect(console.log).toHaveBeenCalledWith('Call API DELETE method.');
    });
});
