All from directory debpkgs:

- File structure:

`pdf2epubEX-3.0.1-1-amd64/DEBIAN/control`
`pdf2epubEX-3.0.1-1-amd64/DEBIAN/postinst`

`pdf2epubEX-3.0.1-1-amd64/DEBIAN/usr/local/bin/pdf2epubEX.sh`
`pdf2epubEX-3.0.1-1-amd64/DEBIAN/tmp/pdf2htmlEX-0.18.8.rc2-master-20200820-ubuntu-20.04-x86_64.deb`

- Commands: 

`chmod 775 pdf2epubEX-3.0.1-1-amd64/DEBIAN/postinstpostinst`
`dpkg-deb --build pdf2epubEX-3.0.1-1-amd64/`

- Result: 

`pdf2epubEX-3.0.1-1-amd64.deb`

- Files:

control:

`Package: pdf2epubEX`
`Version: 3.0.1-1`
`Architecture: amd64`
`Essential: no`
`Priority: optional`
`Depends: poppler-utils, bc, zip, file`
`Maintainer: Eric Dodémont`
`Description: Tool to convert a PDF file (myfile.pdf) to a fixed layout ePub file (myfile.epub). The layout is perfectly retained and all the fonts are embedded.`

postinst:

`apt-get install /tmp/pdf2htmlEX-0.18.8.rc2-master-20200820-ubuntu-20.04-x86_64.deb`
`rm /tmp/pdf2htmlEX-0.18.8.rc2-master-20200820-ubuntu-20.04-x86_64.deb`
`chmod +x /usr/local/bin/pdf2htmlEX`
`ln -s /usr/local/bin/pdf2epubEX.sh /usr/local/bin/pdf2epubEX`
`ln -s /usr/local/bin/pdf2epubEX.sh /usr/local/bin/pdf2epubex`