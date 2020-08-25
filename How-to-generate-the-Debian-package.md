How to generate the Debian package `pdf2epubEX-3.0.1-1-amd64.deb`.

All from directory `debpkgs`:

- File structure:

`pdf2epubEX-3.0.1-1-amd64/DEBIAN/control`<br>
`pdf2epubEX-3.0.1-1-amd64/DEBIAN/postinst`

`pdf2epubEX-3.0.1-1-amd64/usr/local/bin/pdf2epubEX.sh`<br>
`pdf2epubEX-3.0.1-1-amd64/tmp/pdf2htmlEX-0.18.8.rc2-master-20200820-ubuntu-20.04-x86_64.deb`

- Commands: 

`$ chmod 775 pdf2epubEX-3.0.1-1-amd64/DEBIAN/postinstpostinst`<br>
`$ dpkg-deb --build pdf2epubEX-3.0.1-1-amd64/`

Result: `pdf2epubEX-3.0.1-1-amd64.deb`

Test: `lintian pdf2epubEX-3.0.1-1-amd64.deb`

- Files:

control:

`Package: pdf2epubEX`<br>
`Version: 3.0.1-1`<br>
`Architecture: amd64`<br>
`Essential: no`<br>
`Priority: optional`<br>
`Depends: poppler-utils, bc, zip, file`<br>
`Maintainer: Eric Dodémont`<br>
`Description: Tool to convert a PDF file (myfile.pdf) to a fixed layout ePub file (myfile.epub). The layout is perfectly retained and all the fonts are embedded.`

postinst:

`apt-get install /tmp/pdf2htmlEX-0.18.8.rc2-master-20200820-ubuntu-20.04-x86_64.deb`<br>
`rm /tmp/pdf2htmlEX-0.18.8.rc2-master-20200820-ubuntu-20.04-x86_64.deb`<br>
`chmod +x /usr/local/bin/pdf2htmlEX`<br>
`ln -s /usr/local/bin/pdf2epubEX.sh /usr/local/bin/pdf2epubEX`<br>
`ln -s /usr/local/bin/pdf2epubEX.sh /usr/local/bin/pdf2epubex`<br>