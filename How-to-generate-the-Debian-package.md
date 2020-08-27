How to generate the Debian package `pdf2epubex_3.0.2-1_all.deb`.

All from directory `deb-packages`:

`$ sudo cp -Rf pdf2epubex-3.0.1-1-all pdf2epubex_3.0.2-1_all`

- File structure:

`pdf2epubex-3.0.2-1-all/DEBIAN/control` ==> Metadata<br>
`pdf2epubex-3.0.2-1-all/usr/share/doc/pdf2epubex/copyright` ==> License<br>
`pdf2epubex-3.0.2-1-all/bin/pdf2epubEX` ==> The main Bash script

- Ownership:

Owner: root<br>
Rights: all directories & files: chmod 755; control file: chmod -x

- Build the package: 

`$ sudo dpkg-deb --build pdf2epubex-3.0.1-1-all/`

Result: `pdf2epubex_3.0.2-1_all.deb`

- Check the package:

`$ lintian pdf2epubex_3.0.1-1_all.deb`

- Files:

control:

`Package: pdf2epubex`<br>
`Version: 3.0.2-1`<br>
`Architecture: all`<br>
`Priority: optional`<br>
`Depends: pdf2htmlex, poppler-utils, bc, zip, file`<br>
`Maintainer: Eric Dodemont <eric.dodemont@skynet.be>`<br>
`Section: graphics`<br>
`Homepage: https://github.com/dodeeric/pdf2epubEX`<br>
`Description: Converts a PDF to a fixed layout ePub`<br>
 `Tool to convert a PDF file to a fixed layout ePub file`<br>
 `with the layout perfectly retained and all fonts embedded.`<br>

copyright:

`pdf2epubEX`

`MIT License`<br>
`Copyright (c) 2020 Eric Dodémont <eric.dodemont@skynet.be>`<br>
<br>
`Permission is hereby granted, free of charge, to any person obtaining a copy`<br>
`of this software and associated documentation files (the "Software"), to deal`<br>
`in the Software without restriction, including without limitation the rights`<br>
`to use, copy, modify, merge, publish, distribute, sublicense, and/or sell`<br>
`copies of the Software, and to permit persons to whom the Software is`<br>
`furnished to do so, subject to the following conditions:`<br>
<br>
`The above copyright notice and this permission notice shall be included in all`<br>
`copies or substantial portions of the Software.`<br>
<br>
`THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR`<br>
`IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,`<br>
`FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE`<br>
`AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER`<br>
`LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,`<br>
`OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE`<br>
`SOFTWARE.`

pdf2epubEX:

`#!/bin/bash`<br>
`...`

- Debian repository:

With my own domain:<br>
https://repository.dodeeric.be/apt/

Without my own domain:<br>
https://apt.fury.io/dodeeric/<br>
https://dodeeric.fury.land/apt/

Add the repository:

Does not work:

`$ sudo echo "deb [trusted=yes] https://repository.dodeeric.be/apt/ /" > /etc/apt/sources.list.d/dodeeric.list`

Does work:

`$ sudo echo "deb [trusted=yes] https://repository.dodeeric.be/apt/ /" > /tmp/dodeeric.list ; sudo mv /tmp/dodeeric.list /etc/apt/sources.list.d/`