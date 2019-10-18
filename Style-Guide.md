# Style Guide
This guide is based on Python's [PEP8 guide](https://pep8.org/).
 
## VSCode and Omnisharp
C# formatting is done in VSCode with Omnisharp and Workspace settings. The repository contains an `omnisharp.json` file at the root level which defines the rules that are applied when formatting a file with Omnisharp. The basic format is this:

**omnisharp.json**
```
{
    "FormattingOptions": {
        "TabSize": 4,
        <another rule here>
    }
}
```
The Omnisharp JSON schema can be found here: http://json.schemastore.org/omnisharp

Some settings are applied by modifying the VSCode workspace settings (`File` -> `Preferences` -> `Settings` or `Ctrl+,`).


## Code layout

### Indentation
Omnisharp settings:  
`"IndentationSize": 4`

### Tabs or Spaces?
Omnisharp settings:  
`"UseTabs": false`  
`"TabSize": 4`

### Maximum Line Length
A maximum line length is not enforced but **highly recommended**. You can configure a vertical ruler by modifying the  workspace settings file:

**.vscode/settings.json**
```
"editor.rulers": [80]
```

### Curly braces

### Line break before or after a binary operator

### Blank lines

### Imports

## Whitespace

## Trailing commas

## Comments

### Block comments

### Inline comments

### Documentation comments

## Naming conventions

