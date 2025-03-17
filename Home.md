# Notes while trying to build

- title.md : no spaces 
- metadata.yml: if it doesn't work it is probably indentation, let Copilot correct it.
- tried to add categories to the first .md to get content in there >> Didnt work
- removed the following from "Building chapter pages..." to check if this is causing the content not to be pulled.
`--filter pandoc-citeproc \`
`--bibliography references.bib \`
- in metadata.yaml changed abstract > to abstract | (in yml this is for block formatting)
- in metadata.yaml added description with the text of e.g. abstract to show above the TOC in Home



## TODO
- check if content get pulled when category is in the frontmatter of ALL .md files
- make file names lower case
- change pageJS version used, it seems to slow down the build
