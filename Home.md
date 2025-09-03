using CsvHelper;
using CsvHelper.Configuration;
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Globalization;
using System.IO;
using System.Linq;
using System.Text;

namespace Infraestructure.Reports
{
    public class GenericExcelReportGenerator<T> where T : class
    {
        private readonly CsvConfiguration _csvConfig;
        private readonly Encoding _encoding;
        private readonly bool _includeBom;

        // Mantén el ctor sin parámetros para compatibilidad: Invariant + BOM (como tenías)
        public GenericExcelReportGenerator()
            : this(CultureInfo.InvariantCulture, ";", includeBom: true, encoding: Encoding.UTF8)
        { }

        // Nuevo ctor con opciones (por si otra clase quiere ajustar comportamiento)
        public GenericExcelReportGenerator(
            CultureInfo culture,
            string delimiter = ";",
            bool includeBom = true,
            Encoding encoding = null)
        {
            _csvConfig = new CsvConfiguration(culture ?? CultureInfo.InvariantCulture)
            {
                HasHeaderRecord = true,
                Delimiter = delimiter ?? ";"
            };
            _includeBom = includeBom;
            _encoding = encoding ?? Encoding.UTF8;
        }

        public MemoryStream BuildExcel(List<T> lines)
        {
            var ms = new MemoryStream();

            // leaveOpen: true para NO cerrar el MemoryStream al cerrar el writer
            using var writer = new StreamWriter(ms, _encoding, bufferSize: 1024, leaveOpen: true);

            // BOM opcional (mantiene el comportamiento previo de tu clase genérica)
            if (_includeBom) writer.Write('\uFEFF');

            using var csvWriter = new CsvWriter(writer, _csvConfig);

            // Cabeceras por DisplayName pero siguiendo el MISMO orden que properties
            var props = typeof(T).GetProperties();
            var displayNames = TypeDescriptor
                .GetProperties(typeof(T))
                .Cast<PropertyDescriptor>()
                .ToDictionary(p => p.Name, p => p.DisplayName);

            foreach (var prop in props)
            {
                var header = displayNames.TryGetValue(prop.Name, out var dn) ? dn : prop.Name;
                csvWriter.WriteField(header);
            }
            csvWriter.NextRecord();

            // Filas
            if (lines != null)
            {
                foreach (var line in lines)
                {
                    if (line == null) continue;

                    foreach (var prop in props)
                    {
                        try
                        {
                            csvWriter.WriteField(prop.GetValue(line));
                        }
                        catch (Exception ex)
                        {
                            throw new Exception($"Prop {prop.Name} {(ex.InnerException?.Message ?? ex.Message)}");
                        }
                    }
                    csvWriter.NextRecord();
                }
            }

            writer.Flush();
            ms.Position = 0;
            return ms;
        }
    }
}
