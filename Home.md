import { TestBed } from '@angular/core/testing';
import { DownloadService } from './download.service';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';

describe('DownloadService', () => {
  let service: DownloadService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [DownloadService]
    });

    service = TestBed.inject(DownloadService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify(); // Asegura que no haya peticiones pendientes
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  it('should call GET with blob response type', () => {
    const mockUrl = '/test-file.pdf';
    const mockBlob = new Blob(['dummy content'], { type: 'application/pdf' });

    service.download(mockUrl).subscribe(blob => {
      expect(blob).toEqual(mockBlob);
    });

    const req = httpMock.expectOne(mockUrl);
    expect(req.request.method).toBe('GET');
    expect(req.request.responseType).toBe('blob');

    req.flush(mockBlob);
  });
});
