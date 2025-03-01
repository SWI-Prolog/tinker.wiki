# SWI-Tinker: A Prolog playground in your browser

## Tips and tricks

### Dealing with files in SWI-Tinker

The WASM versions contains a _virtual file system_, i.e., a file system in memory.  That contains the Prolog library and a directory `/prolog` where SWI-Tinker starts.  Prolog can compile files from there as well as create files there.   By default, these files do __not persist__.   Files can be created and deleted using the menus above the editor.  All entries that refer to files in `/prolog` are saved to your browser local store on page unload and restored when you return to the page.

  - Use the 📥 button (bottom-right) to download the file as it currently appears in the editor.
  - Use the 📤 button (bottom-right) to upload one or more files.  First click opens a file input widget.  After selecting the files, use 📤 again to upload the files.  The uploaded files are places in the `/prolog` directory and visible in the file dropdown above the editor.   That implies they persist!

In the REPL window (left), you can use commands such as `?- ls.`, `?- pwd.` to examine the files and `?- [file].` to load (consult) them.

#### Loading files directly from the internet

SWI-Tinker can compile files using use_module/1 or one of the other file loading predicates using their URL, e.g.

    ?- use_module('https://raw.githubusercontent.com/ridgeworks/clpBNR/refs/heads/master/prolog/clpBNR.pl').