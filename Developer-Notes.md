The PCjs repository on GitHub contains everything needed to run PCjs computer simulations. All the PCjs emulators run in any modern web browser, with or without a web server, and examples are provided for both local and remote operation.

The project includes:

A simple Node-based web server. (server.js)

Custom Node modules used by the web server. (HTMLOut, MarkOut, DiskDump, FileDump)

A variety of IBM PC and C1P configuration and resource files. (see /apps, /devices and /disks)

The PCx86, PC8080, and C1Pjs client applications, along with "compiled" versions.

A smattering of PCx86 and C1Pjs documentation, along with blog posts, related publications and more.

The bundled web server is not strictly required. Any web server (Node, Apache, Nginx, etc) that can serve the necessary JavaScript files to your browser will work. However, instructions for doing that are beyond the scope of this introduction.

In fact, you can run PCjs simulations without a web server at all, using the "file:" protocol instead of "http:". However, most of the machine configurations require additional resource files (ROMs, disk images, etc), which are included in the project, but unless all the resource files are moved into a single directory (as they are in these Examples), your browser will probably be unable to load all of them, due to security restrictions. Using the bundled web server is the preferred solution.

The project includes a large selection of disk images from various archival sites for you to test on various
configurations. Or you can use your own to test compatibility with pcjs.  