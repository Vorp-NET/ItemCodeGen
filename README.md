# Vorp.NET Item Code Generator

This tool generates a C# static class containing constants for every item stored in your VORP database.  
It helps avoid magic strings and provides a typed way to reference items inside your scripts.

The tool is intentionally simple and runs directly with `dotnet run`.

---

## Features

- Connects to a MySQL database
- Reads all item names from the `items` table
- Generates a `Items.g.cs` file
- Converts item names to PascalCase constants
- No external configuration files required

---

## Requirements

- .NET 8 SDK or newer
- Access to your VORP MySQL database

---

## Usage

Run the tool using `dotnet run` and pass the database parameters:

dotnet run -- --host localhost --database VORPCore --user root --password yourpassword

### Parameters

--host        Database host  
--database    Database name  
--user        Database user  
--password    Database password  

---

## Output

After running, a file named:

Items.g.cs

will be generated in the project directory.

Example output:

namespace VorpSdk.Items
{
    public static class Items
    {
        public const string Bread = "bread";
        public const string Water = "water";
    }
}

---

## Customization

If your items table or column name is different, edit the query inside `Program.cs`:

SELECT item FROM items

---

## Contributing

Contributions are welcome.  
Feel free to open issues or pull requests to improve the generator.