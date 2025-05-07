# Notes while trying to build

- title.md : no spaces 
- metadata.yml: if it doesn't work it is probably indentation, let Copilot correct it.
- tried to add categories to the first .md to get content in there >> Didnt work >> categories are optional, the error had nothing to do with cats
- removed the following from "Building chapter pages..." to check if this is causing the content not to be pulled.
`--filter pandoc-citeproc \`
`--bibliography references.bib \`
  - didn't work, the problem was in the title syntax (spaces + uppercases) and the syntax of reference.bib
- in metadata.yaml changed abstract > to abstract | (in yml this is for block formatting)
- in metadata.yaml added "description" with the text of e.g. abstract to show above the TOC in Home
- corrected path to images in .md (was img/ but folder is named images)
- tried to create bibliography in html output, which was commented out in the html.yml file. So I uncommented it.That actually worked: it adds the bibliography to the end of each chapter. It worked after I corrected the syntax (missing commas) in the references.bib file



## TODO
- check if content get pulled when category is in the frontmatter of ALL .md files
- make file names lower case >> generally it worked, but not immediatly, because there was another error with references,bib (probably syntax error)
- got this in the log: 
`Building chapter pages...`
`⚙️ Processing text/010-introduction.md...`
`Error reading bibliography file references.bib:`
`(line 376, column 1):`
`unexpected 'p'`
  - => commented out citeproc and bibliography in html.yml settings file => didn't solve the problem
  - got this error:
`Building chapter pages...
⚙️ Processing text/010-introduction.md...
Error running filter references.bib:
Could not find executable references.bib`
  - correctly commented out the bib function in html.yml (had not commented out last line)
  - IT WORKED! Content files are build.
- change pageJS version used, it seems to slow down the build
  - npm warn deprecated @babel/polyfill@7.12.1: 🚨 This package has been deprecated in favor of separate inclusion of a polyfill and regenerator-runtime (when needed). See the @babel/polyfill docs (https://babeljs.io/docs/en/babel-polyfill) for more information.
Why using PAgedJS at all? It is not very supported and buggy when installing locally.
> The script references settings/pdf.yml, which defines the use of pagedjs-cli as the engine for PDF generation. This indicates that while Pandoc orchestrates the conversion process, it relies on PagedJS for rendering the final PDF output.
WHAT I CHANGED FOR PDF:
1. workflow file: installed tinyTeX
.sh: uncommented pdf

2. settings pdf.yaml: 
- from: markdown to: PDF (instead of html)
- template: default
- pdf-engine: pdflatex , 
- citeproc true
TODO: Add style (APA file)

`citeproc: true`
`bibliography:`
  `- references.bib`
`# Optional: Specify a citation style`
`csl: styles/apa.csl  # Example path to a citation style file`

deleted template pdf.html and lantern.latex.tex (didn't work), using default, which I added a s a file just for information. Parameters can be set in the metadata file.

PROBLEM TinyTeX not installing as GitHub action SOLVED updated to newest github action command

PROBLEM "lonly item" error message not allowing creation of pdf SOLVED by using newest pandoc github action command with explicit version.

PROBLEM No error message, site created, but no PDF in github pages, but works fine locally. SOLVED not sure how, but adde mkdir -p _temp in the pdf function, even though it was present globally in lantern.sh

Added image slider on top for presentation

Moved Theme Switcher to the top and enlarged it for usability.
TODO adjust "light, Dark" to symbols on content html, too.
