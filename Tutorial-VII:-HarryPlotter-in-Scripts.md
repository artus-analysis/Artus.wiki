*This tutorial is based on the ROOT files generated in the [first step](https://github.com/artus-analysis/Artus/wiki/Tutorial-I:-Introduction#create-root-files-for-testing-purposes).*

# General speeding-up, automation and parallelisation tools

## Caching of inputs from ROOT trees

By default, HarryPlotter caches ROOT objects read in from trees and loads the object without touching the trees in case exactly the same object is needed for the second time. This is only enables for inputs, that are given to HarryPlotter with absolute paths. HarryPlotter does not check whether the original trees have changed when looking for cached objects. This is why it is (currently) disabled for relative paths, that usually point to files that often change (e.g. in testing phases).

It is possible to prevent HarryPlotter to search for and use cached objects via
```bash
harry.py ... --redo-cache
```
but the newly read in objects are saved in a cache in any case. *If plots do not get updated as they should, it is usual problem, that caches are not re-done and this option is very helpful for excluding mistakes.* The identification of hashes is based on a hash of all input options used for a given input object read from a tree. Keep in mind, that hashes are not 100% unique and use `--redo-cache` in case of doubts.

Caches are stored in a central place (`${HP_WORK_BASE_COMMON}/caches`), which is ideally a directory where multiple collaborators have read and write access. Like that they can easily share caches and speed up their common analyses.

In case of any technical problem (e.g. that a cache file cannot be found, opened, written, ...) HarryPlotter falls back to reading inputs directly from trees without any error message. The following commands helps inspecting the caching mechanism.
```bash
harry.py ... --log-level debug | grep cache
```

*Do not forget to delete old caches from time to time.*


## Re-plotting from single JSON file



## Re-plotting from multiple JSON files



## Simple parallel plotting


# Plotting in scripts


