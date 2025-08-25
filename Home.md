using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Net.Http;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services
{
    public class ImagesProvider : IDisposable
    {
        private readonly HttpClient _httpClient;
        private readonly List<Stream> _imageStreams;
        private bool _disposed;

        public ImagesProvider()
        {
            _httpClient = new HttpClient();
            _imageStreams = new List<Stream>();
        }
        public async IAsyncEnumerable<(Stream data, string fileName)> ConvertUrisToStream(IEnumerable<Uri> imageUris)
        {
            ObjectDisposedException.ThrowIf(_disposed, this);

            if (imageUris?.Count() > 0)
            {
                foreach (var uri in imageUris)
                {
                    var stream = await _httpClient.GetStreamAsync(uri);
                    var fileName = Path.GetFileName(uri.LocalPath);
                    yield return (stream, fileName);
                }
            }
        }
        public void Dispose()
        {
            if (_disposed) return;
            foreach (var s in _imageStreams)
            {
                s.Dispose();
            }
            _httpClient.Dispose();
            _disposed = true;
        }
    }
}
