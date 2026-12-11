<h1 align="center">GroupDocs.Annotation</h1>

<h3 align="center">Enterprise Document Annotation API for PDFs, Office files, images, and CAD</h3>

<p>
  <strong>GroupDocs.Annotation</strong> embeds collaborative annotation into your apps. Add, import, export, render, and manage comments, highlights, redactions, watermarks, and drawings across PDF, DOCX, PPTX, XLSX, images, CAD, and more—without external tools.
</p>

[![Product Page](https://img.shields.io/badge/Product%20Page-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.com/annotation/)
[![Docs](https://img.shields.io/badge/Docs-2865E0?style=for-the-badge&logo=Hugo&logoColor=white)](https://docs.groupdocs.com/annotation/)
[![Demos](https://img.shields.io/badge/Demos-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.app/annotation/family)
[![API](https://img.shields.io/badge/API-2865E0?style=for-the-badge&logo=html5&logoColor=white)](https://reference.groupdocs.com/annotation/)
[![Blog](https://img.shields.io/badge/Blog-2865E0?style=for-the-badge&logo=WordPress&logoColor=white)](https://blog.groupdocs.com/category/annotation/)
[![Search](https://img.shields.io/badge/Search-2865E0?style=for-the-badge&logo=searchengin&logoColor=white)](https://search.groupdocs.com/)
[![Support](https://img.shields.io/badge/Support-2865E0?style=for-the-badge&logo=Discourse&logoColor=white)](https://forum.groupdocs.com/c/annotation)
[![Temp License](https://img.shields.io/badge/Temp%20License-2865E0?style=for-the-badge&logo=rocket&logoColor=white)](https://purchase.groupdocs.com/temporary-license)

## Latest Annotation News & Updates
- Released [GroupDocs.Annotation 26.6](https://www.nuget.org/packages/GroupDocs.Annotation/) for .NET, Java, and Python via .NET — see the [release notes](https://releases.groupdocs.com/annotation/net/release-notes/) for the latest fixes and improvements.
- New [Python via .NET](https://pypi.org/project/groupdocs-annotation-net/) port: annotate PDF, Office, image, and CAD files from Python with no Microsoft Office or Adobe Acrobat required.
- Refreshed code examples and documentation across all three platforms.

## Supported Platforms & Repository Groups

### .NET Document Annotation (C#, ASP.NET, WinForms, Services)
Server-side API to render, add, edit, remove, import, export, and search annotations in Office, PDF, images, and CAD.
- **GroupDocs.Annotation-for-.NET**: Core API with rendering, import/export, thumbnails, and cache support.  
  Repo & examples: https://github.com/groupdocs-annotation/GroupDocs.Annotation-for-.NET
- **Demos & UI samples**: Showcase projects for web viewers and annotation workflows.  
  Repo: https://github.com/groupdocs-annotation/GroupDocs.Annotation-for-.NET/tree/master/Demos

```csharp
// Add annotations to a PDF and save only annotated pages
using (var annotator = new Annotator("input.pdf"))
{
    var area = new AreaAnnotation
    {
        Box = new Rectangle(100, 100, 140, 120),
        BackgroundColor = 65535,   // colors are ARGB integers
        PageNumber = 0             // PageNumber is 0-based
    };

    var ellipse = new EllipseAnnotation
    {
        Box = new Rectangle(200, 140, 120, 120),
        BackgroundColor = 16711680,
        PageNumber = 2
    };

    annotator.Add(new List<AnnotationBase> { area, ellipse });
    annotator.Save("result.pdf", new SaveOptions { OnlyAnnotatedPages = true });
}
```

### Java Document Annotation (Maven, Spring)
Native Java library for adding, rendering, and exporting annotations across PDF, Office, images, and CAD.
- Repository: https://github.com/groupdocs-annotation/GroupDocs.Annotation-for-Java

```java
// Quick Java example: add a highlight and save
try (Annotator annotator = new Annotator("contract.pdf")) {
    HighlightAnnotation highlight = new HighlightAnnotation();
    highlight.setPageNumber(0);  // page numbers are 0-based
    highlight.setPoints(Arrays.asList(
        new Point(80, 120), new Point(220, 120),
        new Point(220, 150), new Point(80, 150)
    ));
    annotator.add(highlight);
    annotator.save("contract-annotated.pdf");
}
```

### Python Document Annotation (Python via .NET)
Python wrapper over the .NET engine — add, get, remove, import/export annotations and threaded comments across PDF, Office, images, and CAD, with no MS Office installation required.
- Repository & examples: https://github.com/groupdocs-annotation/GroupDocs.Annotation-for-Python-via-.NET
- PyPI: https://pypi.org/project/groupdocs-annotation-net/

```python
# Add an area annotation to a PDF and save the result
from groupdocs.annotation import Annotator
from groupdocs.annotation.models import Rectangle
from groupdocs.annotation.models.annotation_models import AreaAnnotation
from groupdocs.pydrawing import Color

with Annotator("input.pdf") as annotator:
    area = AreaAnnotation()
    area.box = Rectangle(100, 100, 140, 120)
    area.background_color = Color.yellow.to_argb()  # colors are ARGB integers
    area.page_number = 0                             # page_number is 0-based
    annotator.add(area)
    annotator.save("result.pdf")
```

### MCP Server for AI Agents (Claude, Cursor, Copilot)
Let AI agents add, list and remove annotations on PDF, Word, Excel, PowerPoint and image documents through the GroupDocs engine — **locally over MCP**; no uploads, no cloud, works in evaluation mode out of the box and with your existing license.
* **[GroupDocs.Annotation.Mcp](https://github.com/groupdocs-annotation/GroupDocs.Annotation.Mcp)**: The MCP server (MIT) — one-click IDE install buttons, Docker image, NuGet tool.
* **[GroupDocs.Mcp.Installer](https://github.com/groupdocs/GroupDocs.Mcp.Installer)**: Cross-platform installer — wizard, per-client registration (Claude Desktop, Claude Code, VS Code, VS 2022, Cursor, Windsurf, Cline, Codex), and post-install verification.
* **[GroupDocs.Annotation.Mcp.Tests](https://github.com/groupdocs-annotation/GroupDocs.Annotation.Mcp.Tests)**: Integration suite that verifies every published release on Linux/macOS/Windows.

```bash
# Install and run in one command (.NET 10), then just ask your agent:
dnx GroupDocs.Annotation.Mcp --yes
```

> "Highlight the indemnity clause on page 2 of contract.pdf and comment 'Needs legal review'."
> "List every annotation in design-review.docx and group them by author."

🌐 [Product page](https://products.groupdocs.com/annotation/mcp/) · 📘 [MCP documentation](https://docs.groupdocs.com/annotation/mcp/) · 📦 [NuGet](https://www.nuget.org/packages/GroupDocs.Annotation.Mcp) · 🐳 [Docker](https://github.com/orgs/groupdocs-annotation/packages/container/package/annotation-net-mcp) · [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.groupdocs-annotation/groupdocs-annotation-mcp) · [All GroupDocs MCP servers](https://docs.groupdocs.com/total/mcp/servers/)

## Business Use-Cases
- Review and approval workflows with highlights, stamps, and threaded comments.
- Legal and compliance redaction of sensitive text and regions before sharing.
- Engineering and architecture markups on CAD drawings with shapes and measurements.
- Customer support and QA feedback directly on product docs, manuals, and images.
- Publishing workflows: watermarking drafts, exporting annotations, and creating thumbnails.

## API Key Features & Benefits
- 40+ formats: PDF, DOCX/DOC, XLSX/XLS, PPTX/PPT, VSDX/VSD, DWG/DXF, TIFF/JPG/PNG/BMP, HTML, MSG/EML, ODT/ODS/ODP, RTF, TXT, CSV, and more.
- Annotation objects: area, point, polyline, distance, ellipse, arrow, text field; highlight, underline, strikeout, replacement, link; diagonal/horizontal watermarks.
- Import/export: load existing annotations, export to the original format, or serialize annotations to XML.
- Rendering: view documents as images, generate previews/thumbnails, and render specific pages or regions.
- Loading & cache: load documents from local disk, stream, URL, Amazon S3, Azure Blob, or FTP, with a built-in local cache and pluggable custom cache providers.
- Security & control: password-protected files, page-range processing, remove or update annotations programmatically.

## Supported Formats
- **Office:** DOC, DOCX, DOCM, DOT, DOTM, DOTX, RTF; XLS, XLSX, XLSM, XLSB; PPT, PPTX, PPS, PPSX; VSD, VSDX, VSS, VST
- **Portable:** PDF (including PDF/A profiles)
- **Images:** TIF, TIFF, JPG, JPEG, PNG, BMP
- **CAD:** DWG, DXF
- **Email:** EML, MSG
- **Web & Other:** HTML, ODT, ODS, ODP, DCM, TXT

## Getting Started
- .NET: `Install-Package GroupDocs.Annotation` or `dotnet add package GroupDocs.Annotation`
- Java: Add the `groupdocs-annotation` dependency from the [GroupDocs Repository](https://releases.groupdocs.com/java/repo/).
- Python (via .NET): `pip install groupdocs-annotation-net`
- Run sample projects in the repositories above to annotate PDFs, Office docs, images, or CAD files.

## Technical Support & Resources
- Documentation and tutorials: https://docs.groupdocs.com/annotation/
- Free support forum: https://forum.groupdocs.com/c/annotation
- Temporary license for full-feature evaluation: https://purchase.groupdocs.com/temporary-license
- Product page and downloads: https://products.groupdocs.com/annotation

## Tags
`document-annotation` `pdf-annotation` `office-annotation` `cad-annotation` `image-annotation` `redaction` `watermarking` `commenting` `markup` `review-workflows` `collaborative-annotation` `document-viewer` `annotation-sdk` `dotnet-annotation` `java-annotation` `pdf-commenting` `docx-annotation` `ppt-annotation` `xls-annotation` `web-annotation` `render-annotations`
