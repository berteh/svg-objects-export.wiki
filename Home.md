# svg-objects-export
* Official Documentation: [README](https://github.com/berteh/svg-objects-export/blob/master/README.md)
* Support: [Issues Tracker](https://github.com/berteh/svg-objects-export/issues)

## Usage examples 

Interesting usage examples to integrate in your own workflows:
(please contribute!)

* To export all "group" objects with an id or label that has been modified in inkscape, as long as the id and label don't match:
`./svg-objects-export.py --xpath "//svg:g[@inkscape:label!=@id]" input.svg`

* To export all layers of a file in the area of the page first make sure **all layers are visible** (yes: all at the same time!), save and run:
`./svg-objects-export.py --xpath "//svg:g[@inkscape:groupmode='layer']" --extra '--export-area-page --export-id-only' input.svg`

## Complementary tools
* To turn the png into jpgs from command line there is [imagemagick](http://www.imagemagick.org/): (careful: `mogrify` command overwrites files without warning)
`mogrify -format jpg -quality 100 *.png`