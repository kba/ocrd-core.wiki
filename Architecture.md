# pyocrd Architecture

* Data lifecycle (this should delegate to, potentially local, repository)
  * Create a local workspace directory for tools to run in
  * Transparent translation of file access to URL access/in-archive-access
* Handling input
  * [METS-XML](#METS-XML) with URLs to PAGE XML and images
  * [OCRD-ZIP](#OCRD-ZIP): ZIP with METS-XML as manifest and files included
* Handling output
  * Capture STDERR of tools
  * Capture STDOUT of tools
  * Keep track of mapping input-image <-> output image
  * Produce either
    * METS-XML with files POSTed to data repository or
    * OCRD-ZIP with files and METS combined
* Implement the [CLI](CLI)
  * Represent the `command > implementation` CLI structure in code

## Format handling lib

Makes sense to extract the format handling altogether to a library (e.g. `ocrd-mets`) to reuse as much from there and abstract as much XML API as possible.

Have functionality to convert between OCRD-ZIP and METS-XML with a data repository.

## Formats

### METS-XML

### OCRD-ZIP
