# Plugins

Dotless has a plugin mechanism which allows dotless to be extended.

## Using Plugins

### Through the executable

List all the plugins by using the -l command line switch. This will tell you all the plugins installed.

Install a plugin dll by creating a directory in the same folder as the compiler called "plugins" and putting the dll in their. It should now appear in the list of plugins available.



### Through the ASP handler

## Example Plugins

Dotless has some plugins included.

[RTL plugin](RTLPlugin) - for developing stylesheets that work in both LTR and RTL languages
[ColorSpin Plugin](ColorSpinPlugin) - example plugin that spins all the colours in a stylesheet

## Plugins for Developers