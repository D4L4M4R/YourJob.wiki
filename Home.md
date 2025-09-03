Ahora tengo estas dos clases que tienen la función BuildExcel repetida:

using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Globalization;
using System.IO;
using System.Linq;
using CsvHelper;
using CsvHelper.Configuration;

namespace Infraestructure.Reports
{
    /// <summary>
    /// ExcelGenerator
    /// </summary>
    public class ExcelGenerator
    {
        private CsvConfiguration CsvConfig;

        /// <summary>
        /// Constructor
        /// </summary>
        public ExcelGenerator()
        {
            CsvConfig = new CsvConfiguration(CultureInfo.CurrentCulture)
            {
                HasHeaderRecord = true,
                Delimiter = ";"
            };
        }

        /// <summary>
        /// 
        /// </summary>
        /// <param name="lines"></param>
        /// <returns></returns>
        public MemoryStream BuildExcel<T>(List<T> lines)
        {
            var memoryStream = new MemoryStream();
            var writer = new StreamWriter(memoryStream);
            var csvWriter = new CsvWriter(writer, CsvConfig);

            var displayNames = TypeDescriptor.GetProperties(typeof(T))
                .Cast<PropertyDescriptor>()
                .ToDictionary(p => p.Name, p => p.DisplayName);

            foreach (var name in displayNames.Values)
            {
                csvWriter.WriteField(name);
            }
            csvWriter.NextRecord();

            var properties = typeof(T).GetProperties();
            foreach (var line in lines)
            {
                if (line != null)
                {
                    //Add a new line
                    foreach (var prop in properties)
                    {
                        try
                        {
                            csvWriter.WriteField(prop.GetValue(line));
                        }
                        catch (Exception ex)
                        {
                            throw new Exception($"Prop {prop.Name} " + ex.InnerException?.Message);
                        }
                    }
                    csvWriter.NextRecord();
                }
            }
            writer.Flush();
            memoryStream.Position = 0;
            return memoryStream;
        }

    }
}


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
    /// <summary>
    /// Excel reports generator
    /// </summary>
    /// <typeparam name="T"></typeparam>
    public class GenericExcelReportGenerator<T> where T : class
    {
		private CsvConfiguration CsvConfig;

		/// <summary>
		/// Constructor
		/// </summary>
		public GenericExcelReportGenerator()
		{
			CsvConfig = new CsvConfiguration(CultureInfo.InvariantCulture)
			{
				HasHeaderRecord = true,
				Delimiter = ";"
			};
		}

		/// <summary>
		/// Build excel
		/// </summary>
		/// <param name="lines"></param>
		/// <returns></returns>
		public MemoryStream BuildExcel(List<T> lines)
		{
			var memoryStream = new MemoryStream();
			var writer = new StreamWriter(memoryStream, Encoding.UTF8);

            writer.Write("\uFEFF");

            var csvWriter = new CsvWriter(writer, CsvConfig);

			var displayNames = TypeDescriptor.GetProperties(typeof(T))
				.Cast<PropertyDescriptor>()
				.ToDictionary(p => p.Name, p => p.DisplayName);

			foreach (var name in displayNames.Values)
			{
				csvWriter.WriteField(name);
			}
			csvWriter.NextRecord();

			var properties = typeof(T).GetProperties();
			foreach (var line in lines)
			{
				if (line != null)
				{
					//Add a new line
					foreach (var prop in properties)
					{
						try
						{
							csvWriter.WriteField(prop.GetValue(line));
						}
						catch (Exception ex)
						{
							throw new Exception($"Prop {prop.Name} " + ex.InnerException?.Message);
						}
					}
					csvWriter.NextRecord();
				}
			}
			writer.Flush();
			memoryStream.Position = 0;
			return memoryStream;
		}
	}
}

Cómo puedo refactorizarlas para quitar el código repetido?