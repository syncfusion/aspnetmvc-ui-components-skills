# Getting Started with the ASP.NET MVC Emoji Picker

This guide adds the Emoji Picker to an ASP.NET MVC application with the HTML helper.

## Prerequisites

- An ASP.NET MVC application. Create one with the Microsoft template or with the Syncfusion ASP.NET MVC project extension.
- Check the Syncfusion system requirements for ASP.NET MVC controls before you start.

## Install the package

Install the `Syncfusion.AspNetMvc.EmojiPicker` NuGet package. It depends on the Syncfusion base package, which NuGet installs with it.

In Visual Studio, open *Tools → NuGet Package Manager → Manage NuGet Packages for Solution*, search for `Syncfusion.AspNetMvc.EmojiPicker`, and install it. Or run this command in the Package Manager Console:

```text
Install-Package Syncfusion.AspNetMvc.EmojiPicker
```

## Add the namespace

Add the `Syncfusion.EJ2` namespace to the `Web.config` file under the `Views` folder:

```xml
<namespaces>
    <add namespace="Syncfusion.EJ2"/>
</namespaces>
```

## Add the theme and the script

Open `Views/Shared/_Layout.cshtml`. Add the theme stylesheet and the Syncfusion script inside the `<head>` element. This sample uses the CDN. Replace `<version>` with the Syncfusion release that your project uses, and replace `fluent.css` with the theme that your application uses.

```cshtml
<head>
    ...
    <link rel="stylesheet" href="https://cdn.syncfusion.com/ej2/<version>/fluent.css" />
    <script src="https://cdn.syncfusion.com/ej2/<version>/dist/ej2.min.js"></script>
</head>
```

## Register the script manager

In the same `_Layout.cshtml` file, add the script manager at the end of the `<body>` element:

```cshtml
<body>
    ...
    @Html.EJS().ScriptManager()
</body>
```

## Add the Emoji Picker

The control renders a button. Selecting the button opens the popup with the emoji palette. Add this controller and this view.

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult Default()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Choose an emoji</h4>
    @Html.EJS().EmojiPicker("element").Render()
</div>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }
</style>
```

Save the view as `Views/EmojiPicker/Default.cshtml`. Open `/EmojiPicker/Default` in the application to see the control. Replace `MvcApplication` with the namespace of your project.

## See also

- [Emoji items and categories](emoji-items.md)
- [Events](events.md)
- [Appearance](appearance.md)
