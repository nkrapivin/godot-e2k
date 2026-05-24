# godot-e2k
A patch to build Godot Engine on Elbrus computers.

## How do I use it?

- Clone the engine source of a stable release tag as you normally would
- Apply the patch for the Git tag
- Try to build the engine and the export templates as usual:
- `scons platform=linuxbsd builtin_pcre2_with_jit=no target={editor;template_debug;template_release}`
- See the `bin/` folder

For now, there's only a patch for `4.6.3-stable`.

## I don't want to build it myself!

Check the Releases tab of this repo, you might find pre-built binaries there...
