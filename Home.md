using Microsoft.EntityFrameworkCore.Migrations;

#nullable disable

#pragma warning disable CA1814 // Prefer jagged arrays over multidimensional

namespace RepositorySQLServer.Migrations
{
    /// <inheritdoc />
    public partial class addingFieldTypeRestrictions : Migration
    {
        /// <inheritdoc />
        protected override void Up(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.CreateTable(
                name: "FieldTypeRestriction",
                columns: table => new
                {
                    Code = table.Column<int>(type: "int", nullable: false)
                        .Annotation("SqlServer:Identity", "1, 1"),
                    Description = table.Column<string>(type: "nvarchar(max)", nullable: true)
                },
                constraints: table =>
                {
                    table.PrimaryKey("PK_FieldTypeRestriction", x => x.Code);
                });

            migrationBuilder.CreateTable(
                name: "CarMarketplaceFieldTypeRestriction",
                columns: table => new
                {
                    MarketplaceDelegationId = table.Column<int>(type: "int", nullable: false),
                    FieldTypeRestrictionCode = table.Column<int>(type: "int", nullable: false),
                    Required = table.Column<bool>(type: "bit", nullable: false, defaultValue: true),
                    MarketplaceDelegationSQLId = table.Column<int>(type: "int", nullable: false),
                    Id = table.Column<int>(type: "int", nullable: false)
                        .Annotation("SqlServer:Identity", "1, 1")
                },
                constraints: table =>
                {
                    table.PrimaryKey("PK_CarMarketplaceFieldTypeRestriction", x => new { x.MarketplaceDelegationId, x.FieldTypeRestrictionCode });
                    table.ForeignKey(
                        name: "FK_CarMarketplaceFieldTypeRestriction_FieldTypeRestriction_FieldTypeRestrictionCode",
                        column: x => x.FieldTypeRestrictionCode,
                        principalTable: "FieldTypeRestriction",
                        principalColumn: "Code",
                        onDelete: ReferentialAction.Cascade);
                    table.ForeignKey(
                        name: "FK_CarMarketplaceFieldTypeRestriction_MarketplaceDelegation_MarketplaceDelegationSQLId",
                        column: x => x.MarketplaceDelegationSQLId,
                        principalTable: "MarketplaceDelegation",
                        principalColumn: "Id",
                        onDelete: ReferentialAction.Cascade);
                });

            migrationBuilder.InsertData(
                table: "FieldTypeRestriction",
                columns: new[] { "Code", "Description" },
                values: new object[,]
                {
                    { 1, "Valor1" },
                    { 2, "Valor2" },
                    { 3, "Valor3" }
                });

            migrationBuilder.CreateIndex(
                name: "IX_CarMarketplaceFieldTypeRestriction_FieldTypeRestrictionCode",
                table: "CarMarketplaceFieldTypeRestriction",
                column: "FieldTypeRestrictionCode");

            migrationBuilder.CreateIndex(
                name: "IX_CarMarketplaceFieldTypeRestriction_MarketplaceDelegationSQLId",
                table: "CarMarketplaceFieldTypeRestriction",
                column: "MarketplaceDelegationSQLId");
        }

        /// <inheritdoc />
        protected override void Down(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.DropTable(
                name: "CarMarketplaceFieldTypeRestriction");

            migrationBuilder.DropTable(
                name: "FieldTypeRestriction");
        }
    }
}
