## load(String pathToFlacSharedLibrary)

This function is only visible when the bindings library could not found the _FLAC shared library_ for you. Once you call the load function with a valid flac library, it will appear all the bindings options.

## How the bindings searches for the flac library automatically?

On POSIX systems (Linux, macOS...) it uses the function [`dlopen`][1] to find the library. On Linux, searches for `libFLAC.so` or `libFLAC.so.8`. On macOS, searches for `libFLAC.dylib` or tries loading from `/usr/local/lib/libFLAC.dylib` (for homebrew installations).

On Windows, uses [LoadLibrary][2] and searches `flac.dll` anywhere the `PATH` points to.

On any OS, if you set the environment variable `FLAC_LIBRARY` will load from there, if cannot load the library from the upper steps.

You can see more on [dl.hpp][3] file.


  [1]: http://tldp.org/HOWTO/Program-Library-HOWTO/dl-libraries.html
  [2]: https://msdn.microsoft.com/en-us/library/windows/desktop/ms684175(v=vs.85).aspx
  [3]: https://github.com/melchor629/node-flac-bindings/blob/master/src/dl.hpp