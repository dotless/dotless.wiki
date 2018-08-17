h1. Using .less

h2. From the command line

The command line tool is dotless.Compiler.exe, and it looks something like this:

```bat
$ dotless.Compiler source [destination]
```

The source is the .LESS file you want to compile, and the destination is the (optional) CSS file you want to compile it to. If you don't specify a destination, dotless.Compiler will base it on the source you specified. If the extension of the source file is ".less" you can optionally omit it:

```bat
$ dotless.Compiler style.less style.css
$ dotless.Compiler style
```

Are equivalent.

h2. Watching

dotless.Compiler also comes with an option to watch your .less files for any change, and recompile it automatically:

```bat
$ dotless.Compiler style.less --watch
```

Now, whenever you save your file, or any file which it imports, dotless.Compiler will re-compile it. If there are errors, it will ask you to fix them before continuing.

```bat
Compiling style.less -> style.css [Done]
Hit Enter to stop watching
Watching style.less for changes
Watching import.less for changes
Found change in 'style.less'. Recompiling...
Compiling style.less -> style.css [Done]
```

h2. Using our ASP handler

Add a reference to dotless.Core.dll

Then add the following to your web.config under the `<system.webserver>` section, `<handlers>` subsection:
```
<add name="less-handler" type="dotless.Core.LessCssHttpHandler,dotless.AspNet" path="*.LESS" verb="*" />
```
This tells ASP to use our handler for all files ending in .less.
Next, to configure the handler add the following in the configSections section of your web.config
```
<section name="dotless"	type="dotless.Core.configuration.DotlessConfigurationSectionHandler,dotless.Core" />
```
and now you can configure less parameters in the following section
```
<dotless minifyCss="false"
	cache="true" />
```
If you are running your application under IIS, keep in mind that the application pool needs to have its Managed Pipeline Mode set to Integrated.

h2. From code

Add a reference to dotless.Core.dll

```c#
Less.Parse("div { width: 1 + 1 }");
```

which will output

```css
div {
  width: 2;
}
```

h2. Other ways

"This blog post":https://tedgustaf.com/blog/2010/setup-dotless-in-aspnet-project/ is quite comprehensive