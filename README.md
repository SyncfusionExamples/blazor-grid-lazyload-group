# Blazor DataGrid Lazy Load Grouping

## Overview

This sample demonstrates the Lazy Load Grouping feature in the Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid). Lazy load grouping improves performance when working with large grouped datasets by initially rendering only group caption rows and loading the corresponding child records when a group is expanded. This approach minimizes data processing, reduces memory consumption, and improves responsiveness compared to loading all grouped records at once.

## Key Features

- Demonstrates the Syncfusion Blazor DataGrid lazy load grouping functionality.
- Uses DataGrid grouping to organize records into expandable group sections.
- Loads grouped child records only when a user expands a group caption row.
- Reduces initial rendering overhead by displaying collapsed group captions during the initial load.
- Optimizes large dataset presentation by deferring the loading of nested group content.
- Provides a practical example of improving DataGrid scalability through on-demand data loading.

## Prerequisites

- [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
- [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## Run with Visual Studio

**Visual Studio 2026**:

- Clone or download this repository.
- Open the project (`LazyLoadGroup.csproj`) file.
- Restore the NuGet packages.
- Run the project.

**Visual Studio Code**:

- Clone or download this repository.
- Open the repository folder in Visual Studio Code.
- Open the integrated terminal.
- Ensure that you are in the repository root directory where the `LazyLoadGroup.csproj` file is located.
- Restore the project dependencies:

```shell
dotnet restore
```

- Run the application:

```shell
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Project Structure

- `Components/Pages/Home.razor` - the Syncfusion DataGrid lazy load grouping sample.
- `Components/Layout/` - the main layout and navigation menu.
- `Program.cs` - registers Blazor Server and Syncfusion Blazor services.

## Theme

The sample uses the Syncfusion Fluent 2 theme (`fluent2.css`).

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For feature documentation, see the Syncfusion Lazy Load Grouping documentation: https://help.syncfusion.com/grid-sdk/blazor/data-grid/lazy-load-grouping

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
