using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Net.Http;
using System.Runtime.CompilerServices;
using System.Threading;
using System.Threading.Tasks;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services
{
    public class ImagesProvider : IDisposable
    {
        private readonly HttpClient _httpClient;
        private readonly List<Stream> _imageStreams = new();
        private readonly bool _ownsClient;
        private bool _disposed;

        // Constructor legacy: crea su propio HttpClient (propiedad de la clase)
        public ImagesProvider()
        {
            _httpClient = new HttpClient();
            _ownsClient = true;
        }

        // Nuevo: inyecta un HttpClient (NO lo dispose)
        public ImagesProvider(HttpClient httpClient)
        {
            _httpClient = httpClient ?? throw new ArgumentNullException(nameof(httpClient));
            _ownsClient = false;
        }

        public async IAsyncEnumerable<(Stream data, string fileName)> ConvertUrisToStream(
            IEnumerable<Uri> imageUris,
            [EnumeratorCancellation] CancellationToken cancellationToken = default)
        {
            ObjectDisposedException.ThrowIf(_disposed, this);

            if (imageUris == null) yield break;

            foreach (var uri in imageUris.Where(u => u != null))
            {
                // GET del stream (con cancelación)
                var stream = await _httpClient.GetStreamAsync(uri, cancellationToken).ConfigureAwait(false);
                _imageStreams.Add(stream);

                var fileName = Path.GetFileName(uri.LocalPath);
                yield return (stream, fileName);
            }
        }

        public void Dispose()
        {
            if (_disposed) return;
            foreach (var s in _imageStreams) s.Dispose();
            if (_ownsClient) _httpClient.Dispose();
            _disposed = true;
        }
    }
}
