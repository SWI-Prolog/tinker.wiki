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

### Finding your way around

The `?- edit(What).` command can be used to try and edit anything the system can find from the name `What`, e.g., `?- edit(member).` to view the sources of the `member/2` predicate.

Using `?- explain(Term).` the system will print all information related to `Term`.  Known locations are shown as hyperlinks.

### Debugging

Using `?- trace, mygoal.` you can trace the execution of `mygoal`.  The debugger is still a bit primitive, but usable.

### Controlling the output

The color, bold and underline ANSI escape sequences are supported using `ansi_format/3`.   The REPL screen can be wiped using `cls/0`.

One can add HTML output using html/1, a wrapper around [html//1](https://www.swi-prolog.org/pldoc/doc_for?object=html//1).  For example

    ?- html(['What a ', b(nice), ' ', i(world), br([])]).