Tengo que cubrir para SonarQube esta clase y me piden que cree una imagen en memoria para testear el código:

using System.IO;
using System.Collections.Generic;
using static Infrastructure.Helpers.PricingPaintEvoGermany.PricingComplete;
using SkiaSharp;

namespace Infrastructure.Helpers
{
    /// <summary>
    /// using System.
    /// </summary>
    public partial class PricingPaintEvoGermany : PricingPaintGermanyBase
    {
        private readonly SKColor colorText;
        private readonly SKColor colorTitle;
        private readonly SKColor colorSubtitles;        

        /// <summary>
        /// Image bitmap
        /// </summary>
        private SKBitmap Image { get; }        
        /// <summary>
        /// Image with the EfficcienceEnergyTags information
        /// </summary>
        public SKBitmap ImageForEfficcienceEnergyTags { get; }       
        /// <summary>
        /// Current image height
        /// </summary>
        private int Height { get { return this.Image.Height; } }
        /// <summary>
        /// Current image width
        /// </summary>
        private int Width { get { return this.Image.Width; } }

        /// <summary>
        /// Constructor
        /// </summary>     
        /// <param name="image"></param>
        /// <param name="fields"></param>
        /// <param name="values"></param>
        /// <param name="textCurrency"></param>  
        /// <param name="textMonths"></param>  
        /// <param name="textColor"></param>
        /// <param name="titleColor"></param>
        /// <param name="subtitlesColor"></param>
        /// <param name="fontType"></param>
        /// <param name="textkmYear"></param>
        /// <param name="imageWidth"></param>
        /// <param name="imageHeight"></param>
        /// <param name="imageForEfficcienceEnergyTags"></param>
        public PricingPaintEvoGermany(SKBitmap image, 
                Dictionary<FieldNames, string> fields, 
                Dictionary<FieldNames, string> values, 
                string textCurrency = "€", 
                string textMonths = "meses", 
                string textColor = "#000000", 
                string titleColor = "#000000", 
                string subtitlesColor = "#000000", 
                string fontType = "HelveticaNeue-Light,Helvetica Neue Light,Helvetica Neue,Helvetica,Arial,Lucida Grande,sans-serif", 
                string textkmYear = @"km/año",                
                int imageWidth = 400,
                int imageHeight = 400,
                SKBitmap imageForEfficcienceEnergyTags = null) 
            : base(fields, values, textCurrency, textMonths, textColor, titleColor, subtitlesColor, fontType, textkmYear, imageWidth, imageHeight)
        {                                    
            this.ImageForEfficcienceEnergyTags = imageForEfficcienceEnergyTags;
            this.Image = image;
            SKColor.TryParse(textColor, out colorText);
            SKColor.TryParse(titleColor, out colorTitle);
            SKColor.TryParse(subtitlesColor, out colorSubtitles);                       
        }

        /// <summary>
        /// Validate all is ok
        /// </summary>
        /// <returns></returns>
        private bool ValidateParameters()
        {
            return this.Image != null && this.Image.Width == imageWidth && this.Image.Height == imageHeight && this.fields?.Count > 0 && this.values?.Count > 0;
        }

        /// <summary>
        /// Draw Image
        /// Table
        /// Text for months
        /// Text for kilometers
        /// Text for pricing
        /// </summary>
        /// <returns></returns>
        public override MemoryStream DrawImage()
        {
            var stream = new MemoryStream();
           

            var fontSubTitle = new SKFont(SKTypeface.FromFamilyName(fontType), 9.5F);
            var fontSubTitleBold = new SKFont(SKTypeface.FromFamilyName(fontType), 9.5F);
            var fontTitle = new SKFont(SKTypeface.FromFamilyName(fontType), 13F);
            var stringColorSubTitles = colorSubtitles;
            var stringColorTitles = colorTitle;

            if (!ValidateParameters())
                return null;

            using (var canvas = new SKCanvas(this.Image))
            {                
                if (ImageForEfficcienceEnergyTags != null)
                {
                    WriteImage(canvas, ImageForEfficcienceEnergyTags);
                }

                //Write Title                
                WriteTitle(canvas, fontTitle, stringColorTitles);
                
                WriteFinancialInstitution(canvas, fontSubTitle, fontSubTitleBold, stringColorSubTitles);

                var drawZone = new SKRect(marginLeft, titleHeight + financialInstitutionHeight, Height - titleHeight + financialInstitutionHeight, Width - marginLeft);
                int i = 0;
                WriteNormalizedFields(canvas, fontSubTitle, fontSubTitleBold, stringColorSubTitles, drawZone, out i);
                WriteEnergyFields(canvas, fontSubTitle, fontSubTitleBold, stringColorSubTitles, drawZone, i);

                // Save image
                var resultImage = SKImage.FromBitmap(this.Image);
                var data = resultImage.Encode(SKEncodedImageFormat.Png, 100);
                var _ms = new MemoryStream();
                data.AsStream(true).CopyTo(_ms);
                return _ms;
            }            
        }

        private void WriteImage(SKCanvas canvas, SKBitmap bitmap)
        {
            //Image should have width 188 height 133
            //Draw image
            var pointImage = new SKPoint(marginLeft, 260);
            var sKRect = new SKRect(pointImage.X, pointImage.Y, pointImage.X+ 188, pointImage.Y + 133);           
            canvas.DrawBitmap(bitmap, sKRect);
        }

        private void WriteEnergyFields(SKCanvas canvas, SKFont fontSubTitle, SKFont fontSubTitleBold, SKColor stringColorSubTitles, SKRect drawZone, int i)
        {
            //Write FuelConsumptionText
            if (this.fields.ContainsKey(FieldNames.FuelConsumptionTitle))
            {
                PrintText(canvas, FieldNames.FuelConsumptionTitle, true, fontSubTitleBold, stringColorSubTitles, marginElements, marginLeftDescription, drawZone, i, bold:true);
            }
            i++;
            //Write EnergyConsumptionCombinedText
            if (this.fields.ContainsKey(FieldNames.CombinedConsumption))
            {
                PrintTextValue(canvas, FieldNames.CombinedConsumption, fontSubTitle, stringColorSubTitles, marginElements, marginLeftDescription, drawZone, i);
            }
            i++;
            //Write EnergyConsumptionCombinedText
            if (this.fields.ContainsKey(FieldNames.CityConsumption))
            {
                PrintTextValue(canvas, FieldNames.CityConsumption, fontSubTitle, stringColorSubTitles, marginElements, marginLeftDescription, drawZone, i);
            }
            i++;
            //Write EnergyConsumptionCombinedText
            if (this.fields.ContainsKey(FieldNames.RoadConsumption))
            {

                PrintTextValue(canvas, FieldNames.RoadConsumption, fontSubTitle, stringColorSubTitles, marginElements, marginLeftDescription, drawZone, i);
            }
            i++;
            //Write CO2EmissionTitle
            if (this.fields.ContainsKey(FieldNames.CO2EmissionTitle))
            {
                PrintText(canvas, FieldNames.CO2EmissionTitle, true, fontSubTitleBold, stringColorSubTitles, marginElements, marginLeftDescription, drawZone, i, bold:true);
            }
            i++;
            //Write CO2EmissionCombined
            if (this.fields.ContainsKey(FieldNames.CO2EmissionCombined))
            {

                PrintTextValue(canvas, FieldNames.CO2EmissionCombined, fontSubTitle, stringColorSubTitles, marginElements, marginLeftDescription, drawZone, i);
            }
            i++;
            //Write EnergyConsumptionCombinedTitle
            if (this.fields.ContainsKey(FieldNames.EnergyConsumptionCombinedTitle))
            {
                PrintText(canvas, FieldNames.EnergyConsumptionCombinedTitle, true, fontSubTitleBold, stringColorSubTitles, marginElements, marginLeftDescription, drawZone, i, bold: true);
            }
            i++;
            //Write EnergyConsumptionCombined
            if (this.fields.ContainsKey(FieldNames.EnergyConsumptionCombined))
            {
                PrintTextValue(canvas, FieldNames.EnergyConsumptionCombined, fontSubTitle, stringColorSubTitles, marginElements, marginLeftDescription, drawZone, i);
            }
        }

        private void WriteNormalizedFields(SKCanvas canvas, SKFont fontSubTitle, SKFont fontSubTitleBold, SKColor stringColorSubTitles , SKRect drawZone, out int i)
        {
            var normalizedFields = PricingComplete.GetNormalizedFieldsNames();

            i = 0;
            foreach (var fieldName in normalizedFields)
            {
                if (this.fields.ContainsKey(fieldName))
                {
                    PrintText(canvas, fieldName, true, fontSubTitleBold, stringColorSubTitles, marginElements, 0, drawZone, i,bold:true);
                }
                if (this.values.ContainsKey(fieldName) && !string.IsNullOrWhiteSpace(this.values[fieldName]))
                {
                    string units = string.Empty;
                    if (fieldName == FieldNames.TermsInMonths)
                    {
                        units = this.textMonths;
                    }
                    if (fieldName == FieldNames.YearsKm)
                    {
                        units = this.textkmYear;
                    }
                    PrintText(canvas, fieldName, false, fontSubTitle, stringColorSubTitles, marginElements, marginLeftDescription, drawZone, i, units);
                }
                i++;
            }
        }

        private void WriteFinancialInstitution(SKCanvas canvas, SKFont fontSubTitle, SKFont fontSubTitleBold, SKColor stringColorSubTitles)
        {
            //Write Financial institution
            if (this.fields.ContainsKey(FieldNames.FinancialInstitution) && this.fields[FieldNames.FinancialInstitution] != null)
            {
                SKPoint point = new SKPoint(marginLeft, financialInstitutionYStart);
                string text = this.fields[FieldNames.FinancialInstitution];                
                WriteText(canvas, fontSubTitleBold, stringColorSubTitles, text, point, SKTextAlign.Left, true);
            }
            if (this.values.ContainsKey(FieldNames.FinancialInstitution) && !string.IsNullOrWhiteSpace(this.values[FieldNames.FinancialInstitution]))
            {
                SKPoint point = new SKPoint(marginLeft + marginLeftDescription, financialInstitutionYStart);
                string text = this.values[FieldNames.FinancialInstitution];
                if (text.Length > 80)
                {
                    text = text.Substring(0, 77) + "...";
                }                
                WriteText(canvas, fontSubTitle, stringColorSubTitles, text, point, SKTextAlign.Left);
            }
        }

        private void WriteText(SKCanvas canvas, SKFont font, SKColor color, string text, SKPoint point, SKTextAlign stringFormat, bool bold = false)
        {
            var paint = new SKPaint(font)
            {
                Color = color,
                TextSize = font.Size,
                Typeface = SKTypeface.FromFamilyName(
                            fontType,
                            bold ? SKFontStyleWeight.Bold : SKFontStyleWeight.Medium,
                            SKFontStyleWidth.Normal,
                            SKFontStyleSlant.Upright)
            };
            paint.TextAlign = stringFormat;
            point.Y += 8;
            point.X += 2;
            canvas.DrawText(text, point, paint);
        }        

        private void WriteTitle(SKCanvas canvas, SKFont fontTitle, SKColor stringColorTitles)
        {
            if (this.values.ContainsKey(FieldNames.Title) && !string.IsNullOrWhiteSpace(this.values[FieldNames.Title]))
            {             
                SKPoint point = new SKPoint(marginLeft, 8);
                string text = this.values[FieldNames.Title];
                if (text.Length > (maxLenght + 3))
                {
                    text = text.Substring(0, maxLenght) + "...";
                }
                WriteText(canvas, fontTitle, stringColorTitles, text, point, SKTextAlign.Left);                
            }
        }

        /// <summary>
        /// 1 element
        /// </summary>
        /// <param name="canvas"></param>
        /// <param name="fieldName"></param>
        /// <param name="textType"></param>
        /// <param name="fontSubTitle"></param>
        /// <param name="stringColorSubTitles"></param>        
        /// <param name="marginElements"></param>
        /// <param name="marginLeft"></param>        
        /// <param name="drawZone"></param>
        /// <param name="i"></param>
        /// <param name="units"></param>
        /// <param name="bold"></param>
        private void PrintText(SKCanvas canvas, FieldNames fieldName, bool textType, SKFont fontSubTitle, SKColor stringColorSubTitles, int marginElements, int marginLeft, SKRect drawZone, int i, string units = "", bool bold = false)
        {
            SKPoint point = PointToDraw(marginLeft, i, drawZone, marginElements);
            string text = textType ? this.fields[fieldName] : (this.values[fieldName] + (!string.IsNullOrEmpty(units) ? (" " + units) : string.Empty));            
            WriteText(canvas, fontSubTitle, stringColorSubTitles, text, point, SKTextAlign.Left, bold);
        }

        /// <summary>
        /// Field Value together
        /// </summary>
        /// <param name="canvas"></param>
        /// <param name="fieldsName"></param>      
        /// <param name="fontSubTitle"></param>
        /// <param name="stringColorSubTitles"></param>        
        /// <param name="marginElements"></param>
        /// <param name="marginLeft"></param>        
        /// <param name="drawZone"></param>
        /// <param name="i"></param>
        private void PrintTextValue(SKCanvas canvas, FieldNames fieldsName, SKFont fontSubTitle, SKColor stringColorSubTitles, int marginElements, int marginLeft, SKRect drawZone, int i)
        {
            SKPoint point = PointToDraw(marginLeft, i, drawZone, marginElements);
            string text = GetTextValue(fieldsName);            
            WriteText(canvas, fontSubTitle, stringColorSubTitles, text, point, SKTextAlign.Left);
        }
       
        /// <summary>
        /// Point to draw info
        /// </summary>
        /// <param name="x"></param>
        /// <param name="y"></param>
        /// <param name="drawZone"></param>
        /// <param name="marginTopElements"></param>
        /// <param name="marginTopNormalized"></param>
        /// <returns></returns>
        private SKPoint PointToDraw(int x, int y, SKRect drawZone, int marginTopElements, int marginTopNormalized = 58)
        {
            var xPositionStart = x + drawZone.Left;            
            var yPositionStart = (marginTopElements * y) + drawZone.Top;
            
            SKPoint result = new SKPoint(xPositionStart, yPositionStart);
            return result;
        }
    }
}
