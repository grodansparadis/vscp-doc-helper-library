# ![](/assets/logo_100.png)

# The VSCP helper library

Author 2000-2020 Åke Hedman, [Grodans Paradis AB](https://www.grodansparadis.com), &lt;[akhe@grodansparadis.com](mailto:akhe@grodansparadis.com)&gt;

**Document created**: *${/var/creation-time}*  
**Document version**: ${/var/document-version} 

The VSCP helper library is a collection of library tools for VSCP program development. This library includes most of the helper functionality that is needed by a programmer to interface Level I drivers (previously called CANAL drivers) and functionality to interface a local or remote VSCP daemon (Level II) over TCP/IP and a lot of other things. All helper functionality and all communication functionality is included in the library.

You can either use the library in binary form as a set of C exported functions delivered by a dynamically loaded library or by including a number of C++ classes in your project.

The library is currently available for [c/c++](https://www.vscp.org/#download), [python](https://github.com/grodansparadis/pyvscp) and [node.js]() and is available on Unix/Linux and Windows. It should be easily ported to Mac and other systems.

The library is licensed: under [the  MIT License](https://opensource.org/licenses/MIT) so it can be used freely in open and closed project.

Viewable/downloadable documentation is [here](https://docs.vscp.org/#vscphelper)

[filename](./bottom_copyright.md ':include')

## Manual as PDF

The whole manual is available as a PDF:
[vscp-doc-helper-library.pdf](https://github.com/grodansparadis/vscp-doc-helper-library/releases/download/docs-latest/vscp-doc-helper-library.pdf) (latest, made from the docs on master).
Every release includes the PDF manual of its own version, made by the
**PDF manual** workflow; see [tools/README.md](tools/README.md).
