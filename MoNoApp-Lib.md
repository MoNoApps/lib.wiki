# MoNoApps Lib
This is the CDN Library for MoNoApps.

## Composite
All libraries must be written in ES6. Each class must be attached to their own module name and the file name must to have the pattern
`````js
[MoNoApps].[module].[submodule].[class].lib.js
`````

## Publishing
Concat all files by module/submodule and create the files to be allowed to download.
`````js
[module].js
[module].min.js
````

## Versioning
`````js
v[Mayor].[Minor].[Patch]
`````
