using DocumentFormat.OpenXml;
using DocumentFormat.OpenXml.Packaging;
using DocumentFormat.OpenXml.Spreadsheet;
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Reflection;
using System.Runtime.Serialization;
using System.Text.RegularExpressions;

namespace MarketplaceCommunicator.Helpers
{
	/// <summary>
	/// OpenXMLExcelHelper
	/// </summary>
	public static class OpenXMLExcelHelper
    {
		/// <summary>
		/// SheetInfo
		/// </summary>
		public class SheetInfo
        {
			/// <summary>
			/// SheetName
			/// </summary>
			public string SheetName { get; set; }
			/// <summary>
			/// SheetData
			/// </summary>
			public SheetData SheetData { get; set; }
        }

        /// <summary>
        /// Header info
        /// </summary>
        public class DataHeader
        {
            internal string Name;
            internal int Index;

            /// <summary>
            /// Cons
            /// </summary>
            /// <param name="name"></param>
            /// <param name="index"></param>
            public DataHeader(string name, int index)
            {
                Name = name;
                Index = index;
            }
        }
        /// <summary>
        /// 
        /// </summary>
        /// <typeparam name="T"></typeparam>
        /// <param name="objects"></param>
        /// <param name="sheetName"></param>
        /// <returns></returns>
        public static MemoryStream CreateExcelStreamFromObjects<T>(IEnumerable<T> objects, string sheetName = "Sheet1") where T : class
        {
            return ExportObjectsToExcel(objects, sheetName);
        }
        /// <summary>
        /// 
        /// </summary>
        /// <typeparam name="T"></typeparam>
        /// <param name="sheet"></param>
        /// <param name="workbookPart"></param>
        /// <returns></returns>
        public static IEnumerable<T> ConvertSheetToObjects<T>(this Sheet sheet, WorkbookPart workbookPart) where T : new()
        {
            WorksheetPart worksheetPart = (WorksheetPart)workbookPart.GetPartById(sheet.Id);
            
            SheetData sheetData = worksheetPart.Worksheet.Elements<SheetData>().FirstOrDefault();

            if (sheetData == null)
                yield break;

            MemberInfo[] members = typeof(T).GetMembers()
                .Where(m => m.MemberType == MemberTypes.Field || m.MemberType == MemberTypes.Property)
                .ToArray();

            Row firstRow = sheetData.Elements<Row>().FirstOrDefault();

            List<DataHeader> dataHeaders = GetDataHeaders(firstRow, workbookPart);

            foreach (Row row in sheetData.Elements<Row>().Skip(1))
            {
                T obj = new T();
                var hasValue = false;

                foreach (DataHeader dataHeader in dataHeaders)
                {
                    //Find the propery that corresponds to the column name
                    MemberInfo member = members.FirstOrDefault(p => p.Name.Equals(dataHeader.Name, StringComparison.OrdinalIgnoreCase));
                    if (member == null)
                    {
                        continue; //Column not found in object
                    }

                    //Get the cell corresponding to column index
                    Cell cell = row.Elements<Cell>().FirstOrDefault(c => CellReferenceToColumnIndex(GetColumnName(c.CellReference)) == dataHeader.Index);
                    string cellValue;

                    if (cell == null)
                    {
                        cellValue = null;
                        continue; //The cell does not exist in this row or it does not have value
                    }

                    cellValue = GetCellValue(workbookPart, cell);
                    object typedValue;

                    if (member is FieldInfo field)
                    {
                        typedValue = Convert.ChangeType(cellValue, ((FieldInfo)member).FieldType);
                        field.SetValue(obj, typedValue);

                        if (typedValue != null)
                            hasValue = true;
                    }
                    else if (member is PropertyInfo property)
                    {
                        typedValue = Convert.ChangeType(cellValue, ((PropertyInfo)member).PropertyType);
                        property.SetValue(obj, typedValue);

                        if (typedValue != null)
                            hasValue = true;
                    }
                }

                if (hasValue)
                    yield return obj;
            }
        }
		/// <summary>
		/// ExportObjectsToExcel
		/// </summary>
		/// <typeparam name="T"></typeparam>
		/// <param name="objects"></param>
		/// <param name="sheetName"></param>
		/// <returns></returns>
		public static MemoryStream ExportObjectsToExcel<T>(IEnumerable<T> objects, string sheetName = "Sheet1") where T : class
        {
            // Create a new MemoryStream to store the Excel data
            MemoryStream memoryStream = new MemoryStream();

            // Use the existing logic to write data to the MemoryStream
            ExportObjectsToStream(objects, memoryStream, sheetName);

            // Reset the position of the MemoryStream to ensure data is ready for reading
            memoryStream.Position = 0;

            // Return the MemoryStream with Excel data
            return memoryStream;
        }
		/// <summary>
		/// ExportObjectsToExcel
		/// </summary>
		/// <typeparam name="T"></typeparam>
		/// <param name="objects"></param>
		/// <param name="filePath"></param>
		/// <param name="sheetName"></param>
		public static void ExportObjectsToExcel<T>(IEnumerable<T> objects, string filePath, string sheetName = "Sheet1") where T : class
        {
            using (FileStream fileStream = new FileStream(filePath, FileMode.Create, FileAccess.Write))
            {
                ExportObjectsToStream(objects, fileStream, sheetName);
            }
        }
		/// <summary>
		/// GetSheetInfoFromObjects
		/// </summary>
		/// <typeparam name="T"></typeparam>
		/// <param name="objects"></param>
		/// <param name="sheetName"></param>
		/// <returns></returns>
		public static SheetInfo GetSheetInfoFromObjects<T>(IEnumerable<T> objects, string sheetName = "Sheet1")
        {
            SheetData sheetData = new SheetData();

            MemberInfo[] members = typeof(T).GetMembers()
                .Where(m => m.MemberType == MemberTypes.Field || m.MemberType == MemberTypes.Property)
                .ToArray();

            // Write headers to the first row
            Row headerRow = new Row() { RowIndex = 1 }; // RowIndex starts from 1
            int columnIndex = 1;
            foreach (var member in members)
            {
                string cellReference = GetColumnName(columnIndex) + "1"; // CellReference for the first row
                headerRow.AppendChild(CreateCell(member.Name, cellReference));
                columnIndex++;
            }
            sheetData.AppendChild(headerRow);

            // Write object data to subsequent rows
            int rowIndex = 2; // Start from row 2 (after header)
            foreach (var obj in objects)
            {
                Row dataRow = new Row() { RowIndex = (uint)rowIndex };
                columnIndex = 1;
                foreach (var member in members)
                {
                    string cellReference = GetColumnName(columnIndex) + rowIndex.ToString();
                    object value = null;

                    if (member is FieldInfo field)
                    {
                        value = field.GetValue(obj);
                    }
                    else if (member is PropertyInfo property)
                    {
                        value = property.GetValue(obj);
                    }

                    string valueString = value != null ? value.ToString() : "";
                    dataRow.AppendChild(CreateCell(valueString, cellReference));
                    columnIndex++;
                }
                sheetData.AppendChild(dataRow);
                rowIndex++;
            }

            SheetInfo sheetInfo = new SheetInfo
            {
                SheetName = sheetName,
                SheetData = sheetData
            };

            return sheetInfo;
        }
		/// <summary>
		/// GetExcelStream
		/// </summary>
		/// <param name="sheets"></param>
		/// <returns></returns>
		public static MemoryStream GetExcelStream(IEnumerable<SheetInfo> sheets)
        {
            MemoryStream memoryStream = new MemoryStream();

            using (SpreadsheetDocument spreadsheetDocument = SpreadsheetDocument.Create(memoryStream, SpreadsheetDocumentType.Workbook))
            {
                WorkbookPart workbookPart = spreadsheetDocument.AddWorkbookPart();
                workbookPart.Workbook = new Workbook();

                Sheets workbookSheets = spreadsheetDocument.WorkbookPart.Workbook.AppendChild(new Sheets());
                uint sheetId = 1;

                foreach (var sheetInfo in sheets)
                {
                    var sheetData = sheetInfo.SheetData;

                    // Agregar un nuevo WorksheetPart al WorkbookPart
                    WorksheetPart worksheetPart = workbookPart.AddNewPart<WorksheetPart>();
                    worksheetPart.Worksheet = new Worksheet(sheetData); // Aquí se asigna directamente el SheetData al Worksheet

                    // Crear un nuevo Sheet para esta hoja de cálculo
                    Sheet sheet = new Sheet()
                    {
                        Id = spreadsheetDocument.WorkbookPart.GetIdOfPart(worksheetPart),
                        SheetId = sheetId++,
                        Name = sheetInfo.SheetName
                    };

                    // Agregar la hoja al Workbook
                    workbookSheets.Append(sheet);
                }
            }

            return memoryStream;
        }
		/// <summary>
		/// ConvertToSheetData
		/// </summary>
		/// <param name="sheet"></param>
		/// <param name="workbookPart"></param>
		/// <returns></returns>
		public static SheetData ConvertToSheetData(this Sheet sheet, WorkbookPart workbookPart)
        {
            WorksheetPart worksheetPart = (WorksheetPart)workbookPart.GetPartById(sheet.Id);
            return worksheetPart.Worksheet.Elements<SheetData>().FirstOrDefault();
        }
		/// <summary>
		/// SaveWorksheetsToExcel
		/// </summary>
		/// <param name="worksheets"></param>
		/// <param name="filePath"></param>
		public static void SaveWorksheetsToExcel(IEnumerable<Worksheet> worksheets, string filePath)
        {
            using (SpreadsheetDocument spreadsheetDocument = SpreadsheetDocument.Create(filePath, SpreadsheetDocumentType.Workbook))
            {
                WorkbookPart workbookPart = spreadsheetDocument.AddWorkbookPart();
                workbookPart.Workbook = new Workbook();

                Sheets sheets = spreadsheetDocument.WorkbookPart.Workbook.AppendChild(new Sheets());
                uint sheetId = 1;

                foreach (var worksheet in worksheets)
                {
                    WorksheetPart worksheetPart = workbookPart.AddNewPart<WorksheetPart>();
                    worksheetPart.Worksheet = worksheet;

                    Sheet sheet = new Sheet() { Id = spreadsheetDocument.WorkbookPart.GetIdOfPart(worksheetPart), SheetId = sheetId, Name = $"Sheet{sheetId}" };
                    sheets.Append(sheet);
                    sheetId++;
                }
            }
        }
		/// <summary>
		/// GetHeaderColumnNames
		/// </summary>
		/// <param name="workbookPart"></param>
		/// <param name="sheet"></param>
		/// <returns></returns>
		/// <exception cref="HeaderException"></exception>
		public static List<string> GetHeaderColumnNames(WorkbookPart workbookPart, Sheet sheet)
        {
            WorksheetPart worksheetPart = (WorksheetPart)workbookPart.GetPartById(sheet.Id);

            SheetData sheetData = worksheetPart.Worksheet.Elements<SheetData>().FirstOrDefault();

            if (sheetData == null)
                throw new HeaderException("There are no columns in the sheet");

            Row firstRow = sheetData.Elements<Row>().FirstOrDefault();

            if (firstRow == null)
            {
                List<string> errors = new()
                {
                    $"There are no columns in worksheet '{sheet.Name}'."
                };
                throw new HeaderException("No data in the sheet, please include at least the headers", errors);
            }

            List<string> columnNames = new();

            foreach (Cell cell in firstRow.Elements<Cell>())
            {
                string columnName = GetCellValue(workbookPart, cell);
                columnNames.Add(columnName);
            }

            return columnNames;
        }

        private static void ExportObjectsToStream<T>(IEnumerable<T> objects, Stream stream, string sheetName = "Sheet1") where T : class
        {
            // Create a new Excel document
            using (SpreadsheetDocument spreadsheetDocument = SpreadsheetDocument.Create(stream, SpreadsheetDocumentType.Workbook))
            {
                WorkbookPart workbookPart = spreadsheetDocument.AddWorkbookPart();
                workbookPart.Workbook = new Workbook();

                WorksheetPart worksheetPart = workbookPart.AddNewPart<WorksheetPart>();
                worksheetPart.Worksheet = new Worksheet(new SheetData());

                Sheets sheets = spreadsheetDocument.WorkbookPart.Workbook.AppendChild(new Sheets());
                Sheet sheet = new Sheet() { Id = spreadsheetDocument.WorkbookPart.GetIdOfPart(worksheetPart), SheetId = 1, Name = sheetName };
                sheets.Append(sheet);

                // Retrieve members of type T
                MemberInfo[] members = typeof(T).GetMembers()
                    .Where(m => m.MemberType == MemberTypes.Field || m.MemberType == MemberTypes.Property)
                    .ToArray();

                // Write headers to the first row
                Row headerRow = new Row() { RowIndex = 1 }; // RowIndex starts from 1
                int columnIndex = 1;
                foreach (var member in members)
                {
                    string cellReference = GetColumnName(columnIndex) + "1"; // CellReference for the first row
                    headerRow.AppendChild(CreateCell(member.Name, cellReference));
                    columnIndex++;
                }
                worksheetPart.Worksheet.GetFirstChild<SheetData>().AppendChild(headerRow);

                // Write object data to subsequent rows
                int rowIndex = 2; // Start from row 2 (after header)
                foreach (var obj in objects)
                {
                    Row dataRow = new Row() { RowIndex = (uint)rowIndex };
                    columnIndex = 1;
                    foreach (var member in members)
                    {
                        string cellReference = GetColumnName(columnIndex) + rowIndex.ToString();
                        object value = null;

                        if (member is FieldInfo field)
                        {
                            value = field.GetValue(obj);
                        }
                        else if (member is PropertyInfo property)
                        {
                            value = property.GetValue(obj);
                        }

                        string valueString = value != null ? value.ToString() : "";
                        dataRow.AppendChild(CreateCell(valueString, cellReference));
                        columnIndex++;
                    }
                    worksheetPart.Worksheet.GetFirstChild<SheetData>().AppendChild(dataRow);
                    rowIndex++;
                }
            }
        }

        private static Cell CreateCell(string text, string cellReference)
        {
            Cell cell = new Cell();
            cell.DataType = CellValues.String;
            cell.CellValue = new CellValue(text);
            cell.CellReference = cellReference;
            return cell;
        }

        private static List<DataHeader> GetDataHeaders(Row headerRow, WorkbookPart workbookPart)
        {
            List<DataHeader> headers = new();

            foreach (Cell cell in headerRow.Elements<Cell>())
            {
                string columnName = GetCellValue(workbookPart, cell);
                int columnIndex = CellReferenceToColumnIndex(GetColumnName(cell.CellReference));
                headers.Add(new DataHeader(columnName, columnIndex));
            }

            return headers;
        }

        private static string GetColumnName(int columnIndex)
        {
            string columnName = "";

            while (columnIndex > 0)
            {
                int remainder = (columnIndex - 1) % 26;
                columnName = Convert.ToChar(65 + remainder) + columnName;
                columnIndex = (columnIndex - remainder) / 26;
            }

            return columnName;
        }

        /// <summary>
        /// Obtains the column name from the cell reference
        /// </summary>
        /// <param name="cellReference"></param>
        /// <returns></returns>
        private static string GetColumnName(string cellReference)
        {
            return Regex.Replace(cellReference.ToUpper(), @"[\d]", string.Empty);
        }

        /// <summary>
        /// Converts a cell reference like ('A1', 'B2', etc) to numeric index of the column based on the column letter (starting with 0).
        /// 
        /// For each character, it multiplies the current column index by 26 and adds the character value minus the ASCII value of 'A' plus 1.
        /// This converts letters to numbers based on their position in the alphabet ('A' would be 1, 'B' would be 2, etc).
        /// Substracting 1 from the end adjusts the index to start from 0.
        /// </summary>
        /// <param name="cellReference"></param>
        private static int CellReferenceToColumnIndex(string cellReference)
        {
            int columnIndex = 0;
            string columnReference = Regex.Replace(cellReference.ToUpper(), @"[\d]", string.Empty);

            foreach (char c in columnReference)
            {
                columnIndex = columnIndex * 26 + (c - 'A' + 1);
            }

            return columnIndex - 1;
        }

        private static string GetCellValue(WorkbookPart workbookPart, Cell cell)
        {
            string value = cell.InnerText;

            if (cell.DataType != null && cell.DataType.Value == CellValues.SharedString)
            {
                SharedStringTablePart stringTablePart = workbookPart.GetPartsOfType<SharedStringTablePart>().FirstOrDefault();

                if (stringTablePart != null)
                {
                    value = stringTablePart.SharedStringTable.ElementAt(int.Parse(value)).InnerText;
                }
            }

            return string.IsNullOrEmpty(value) ? null : value;
        }
    }
	/// <summary>
	/// HeaderException when processing excel
	/// </summary>
	[Serializable]
    public class HeaderException : ApplicationException
    {
        /// <summary>
        /// Errors
        /// </summary>
        public List<string> Errors;

		/// <summary>
		/// Cons
		/// </summary>
		public HeaderException()
        {
        }
		/// <summary>
		/// Cons
		/// </summary>
		/// <param name="message"></param>
		public HeaderException(string message) : base(message)
        {
        }
		/// <summary>
		/// Cons
		/// </summary>
		/// <param name="message"></param>
		/// <param name="errors"></param>
		public HeaderException(string message, List<string> errors) : this($"{message}: {string.Join("; ", errors)}")
        {
            this.Errors = errors;
        }
		/// <summary>
		/// Cons
		/// </summary>
		/// <param name="message"></param>
		/// <param name="innerException"></param>
		public HeaderException(string message, Exception innerException) : base(message, innerException)
        {
        }
        /// <summary>
        /// Cons
        /// </summary>
        /// <param name="info"></param>
        /// <param name="context"></param>
#if NET8_0_OR_GREATER
        [Obsolete(DiagnosticId = "SYSLIB0051")]
#endif
        protected HeaderException(SerializationInfo info, StreamingContext context) : base(info, context)
        {
        }
    }
}
