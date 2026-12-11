# Blazor-FileManager-Word-PDF

## Overview

This sample demonstrates how to preview PDF and Word documents within a Blazor Web App using the Syncfusion [Blazor File Manager](https://www.syncfusion.com/blazor-components/blazor-file-manager).

The sample allows users to browse files through the File Manager and open supported PDF or Word documents in a dialog. The PDF viewer renders PDF files, while the Word Processor loads and displays Word documents in the browser.

## Key Features

- Integrates the Syncfusion Blazor File Manager component in a Blazor Web App.
- Previews PDF documents using the `SfPdfViewerServer` component.
- Opens Word documents using the `SfDocumentEditorContainer` component.
- Uses the `SfDialog` component for an in-app document preview experience.
- Displays PDF and Word documents selected from the File Manager in the dialog.
- Supports file and folder operations through `FileManagerController.cs` and `PhysicalFileProvider.cs`.
- Includes PDF, Word, image, audio, video, and spreadsheet sample files in the `wwwroot/Files` directory.

## Prerequisites

- [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) or [Visual Studio Code](https://code.visualstudio.com/)
- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)

## How to Run the Project

**Visual Studio 2022**

1. Clone or download this repository.
2. Open the following solution file:

   `Blazor_FileManager_Word_PDF.sln`

3. Restore NuGet packages.
4. Build the project.
5. Run the application using `Ctrl+F5`.

**Visual Studio Code**

1. Open the repository folder in Visual Studio Code.
2. Open a terminal and navigate to the project directory where the `Blazor_FileManager_Word_PDF.csproj` file is located.
3. Restore the required packages:

```bash
dotnet restore
```

4. Run the application:

```bash
dotnet run
```

5. Open the local URL displayed in the terminal after the application starts.

## Usage

The File Manager displays files from the `wwwroot/Files` directory. Select a supported PDF or Word document to open its preview in the dialog.

Supported preview behavior:

- PDF files are rendered in the Blazor PDF Viewer.
- Word files are opened in the Blazor Word Processor.
- Unsupported file types display an unavailable-preview message.

## Configuration

The preview behavior is implemented in `Components/Pages/Index.razor`. File Manager operations are handled by `Controllers/FileManagerController.cs` and `Data/PhysicalFileProvider.cs`.

The sample files are stored in the `wwwroot/Files` directory and can be replaced or extended with application-specific files.

## Project Structure

`Components/Pages/Index.razor` - Hosts the File Manager, Dialog, PDF Viewer, and Word Processor components.

`Controllers/FileManagerController.cs` - Processes File Manager operations.

`Data/PhysicalFileProvider.cs` - Provides physical file system operations for the sample.

`wwwroot/Files` - Contains the sample files available in the File Manager.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- File Manager documentation: [Getting started with File Manager](https://help.syncfusion.com/file-manager-sdk/blazor/getting-started-with-web-app)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing) before using Syncfusion components in your own applications.
