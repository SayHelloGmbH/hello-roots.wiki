Alignment constraint widths are used to define how wide Blocks appear in the 
main content column. The regular Blocks are constrained to the width assigned 
to `--constraint-narrow`, those with `.alignwide` use `--constraint-wide` and those 
with `.alignfull` use `--constraint-full`. The latter is usually 100% of the browser 
width, but can be set to specific widths in some projects.

These CSS variables are automatically created with the appropriate values within the 
[_trumps/_alignments.scss](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/styles/_trumps/_alignment.scss#L1) 
file. Numeric values will be converted to EM automatically - so that visitor browser 
settings are respected - and other values will be passed through as-is.

If you need to add a new constraint definition, add it to the [settings.json](https://github.com/SayHelloGmbH/hello-roots/blob/master/assets/settings.json#L64) file.