using DocumentFormat.OpenXml.Packaging;
using DocumentFormat.OpenXml.Spreadsheet;
using MarketplaceCommunicator.Helpers;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using Xunit;

public class OpenXMLExcelHelperTests_L0
{
    public class TestModel
    {
        public string Name { get; set; }
        public int Age { get; set; }
    }

    [Fact]
    public void CreateExcelStreamFromObjects_ShouldReturnValidStream()
    {
        // Arrange
        var data = new List<TestModel> {
            new TestModel { Name = "Alice", Age = 30 },
            new TestModel { Name = "Bob", Age = 25 }
        };

        // Act
        var stream = OpenXMLExcelHelper.CreateExcelStreamFromObjects(data);

        // Assert
        Assert.NotNull(stream);
        Assert.True(stream.Length > 0);
    }

    [Fact]
    public void GetExcelStream_ShouldReturnValidStream_WithGivenSheetInfo()
    {
        // Arrange
        var sheetInfo = OpenXMLExcelHelper.GetSheetInfoFromObjects(new[] {
            new TestModel { Name = "Charlie", Age = 40 }
        });

        // Act
        var stream = OpenXMLExcelHelper.GetExcelStream(new[] { sheetInfo });

        // Assert
        Assert.NotNull(stream);
        Assert.True(stream.Length > 0);
    }

    [Fact]
    public void ConvertSheetToObjects_ShouldReturnEquivalentObjects()
    {
        // Arrange
        var originalData = new List<TestModel> {
            new TestModel { Name = "Daisy", Age = 28 }
        };

        var stream = OpenXMLExcelHelper.CreateExcelStreamFromObjects(originalData);
        stream.Position = 0;

        using var doc = SpreadsheetDocument.Open(stream, false);
        var sheet = doc.WorkbookPart.Workbook.Sheets.Elements<Sheet>().First();

        // Act
        var result = sheet.ConvertSheetToObjects<TestModel>(doc.WorkbookPart).ToList();

        // Assert
        Assert.Single(result);
        Assert.Equal("Daisy", result[0].Name);
        Assert.Equal(28, result[0].Age);
    }

    [Fact]
    public void GetHeaderColumnNames_ShouldReturnCorrectHeaders()
    {
        // Arrange
        var data = new List<TestModel> {
            new TestModel { Name = "Eva", Age = 33 }
        };

        var stream = OpenXMLExcelHelper.CreateExcelStreamFromObjects(data);
        stream.Position = 0;

        using var doc = SpreadsheetDocument.Open(stream, false);
        var sheet = doc.WorkbookPart.Workbook.Sheets.Elements<Sheet>().First();

        // Act
        var headers = OpenXMLExcelHelper.GetHeaderColumnNames(doc.WorkbookPart, sheet);

        // Assert
        Assert.Contains("Name", headers);
        Assert.Contains("Age", headers);
    }

    [Fact]
    public void GetHeaderColumnNames_EmptySheet_ShouldThrowHeaderException()
    {
        // Arrange
        using var stream = new MemoryStream();
        using (var doc = SpreadsheetDocument.Create(stream, SpreadsheetDocumentType.Workbook))
        {
            var wbPart = doc.AddWorkbookPart();
            wbPart.Workbook = new Workbook();
            var wsPart = wbPart.AddNewPart<WorksheetPart>();
            wsPart.Worksheet = new Worksheet(new SheetData());

            var sheets = wbPart.Workbook.AppendChild(new Sheets());
            var sheet = new Sheet
            {
                Id = doc.WorkbookPart.GetIdOfPart(wsPart),
                SheetId = 1,
                Name = "EmptySheet"
            };
            sheets.Append(sheet);
        }

        stream.Position = 0;
        using var reopen = SpreadsheetDocument.Open(stream, false);
        var firstSheet = reopen.WorkbookPart.Workbook.Sheets.Elements<Sheet>().First();

        // Act & Assert
        var ex = Assert.Throws<HeaderException>(() =>
            OpenXMLExcelHelper.GetHeaderColumnNames(reopen.WorkbookPart, firstSheet));

        Assert.Contains("No data in the sheet", ex.Message);
    }
}
