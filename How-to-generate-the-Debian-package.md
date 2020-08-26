How to generate the Debian package `pdf2epubex-3.0.1-1-all.deb`.

All from directory `deb-packages`:

- File structure:

`pdf2epubex-3.0.1-1-all/DEBIAN/control` ==> Metadata<br>
`pdf2epubex-3.0.1-1-all/usr/share/doc/pdf2epubex/copyright` ==> License<br>
`pdf2epubex-3.0.1-1-all/bin/pdf2epubEX` ==> The main Bash script

- Ownership:

Owner: root<br>
Rights:<br>
  all directories & files: chmod 755<br>
  control file: chmod -x

- Build the package: 

`$ sudo dpkg-deb --build pdf2epubex-3.0.1-1-all/`

Result: `pdf2epubex-3.0.1-1-all.deb`

- Check the package:

`$ lintian pdf2epubex-3.0.1-1-all.deb`

- Files:

control:

`Package: pdf2epubex`
`Version: 3.0.1-1`
`Architecture: all`
`Priority: optional`
`Depends: pdf2htmlex, poppler-utils, bc, zip, file`
`Maintainer: Eric Dodemont <eric.dodemont@skynet.be>`
`Section: graphics   `
`Homepage: https://github.com/dodeeric/pdf2epubEX`
`Description: Converts a PDF to a fixed layout ePub`
 `Tool to convert a PDF file to a fixed layout ePub file`
 `with the layout perfectly retained and all fonts embedded.`

copyright:

`pdf2epubEX`

`MIT License`
`Copyright (c) 2020 Eric Dodémont <eric.dodemont@skynet.be>`

`Permission is hereby granted, free of charge, to any person obtaining a copy`
`of this software and associated documentation files (the "Software"), to deal`
`in the Software without restriction, including without limitation the rights`
`to use, copy, modify, merge, publish, distribute, sublicense, and/or sell`
`copies of the Software, and to permit persons to whom the Software is`
`furnished to do so, subject to the following conditions:`

`The above copyright notice and this permission notice shall be included in all`
`copies or substantial portions of the Software.`

`THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR`
`IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,`
`FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE`
`AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER`
`LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,`
`OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE`
`SOFTWARE.`

pdf2epubex:

`#!/bin/bash`
`...`