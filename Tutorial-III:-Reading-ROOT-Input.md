*This tutorial is based on the ROOT files generated in the [first step](https://github.com/artus-analysis/Artus/wiki/Tutorial-I:-Introduction#create-root-files-for-testing-purposes).*

# Reading from ROOT trees or ntuples

## Histograms

### Simple examples and parameter expansions

* #### Different files
	```bash
	harry.py -i gaussians.root gaussians1000.root -f gaussians -x var0
	```
	[<img src="plots/histograms_2files.png" alt="plots/histograms_2files.png" width="48%"/>](plots/histograms_2files.json)

* #### Different trees
	```bash
	harry.py -i gaussians3.root -f gaussians1 gaussians2 -x var0
	```
	[<img src="plots/histograms_2trees.png" alt="plots/histograms_2trees.png" width="48%"/>](plots/histograms_2trees.json)

* #### Different expressions
	```bash
	harry.py -i gaussians3.root -f gaussians1 -x var0 var1
	```
	[<img src="plots/histograms_2expressions.png" alt="plots/histograms_2expressions.png" width="48%"/>](plots/histograms_2expressions.json)

### Binning options


### Profiling options


### Proxy options

The ROOT function [`TTree::Draw`](https://root.cern.ch/doc/master/classTTree.html#a73450649dc6e54b5b94516c468523e45) offers a possibility to execute C++ macros when processing trees. These macros need to be created by the function [`TTree::MakeProxy`](https://root.cern.ch/doc/master/classTTree.html#ada77a45ad7c8991d0d032a2962ac3f92). HarryPlotter supports this mechanism and takes care of creating and compiling this code. Users can use this mode with the setting `--tree-draw-options proxy` and provide code at `-x` (not `-y/z`) and `-w` to provide for the extraction of float values to be plotted and float values for weights and cuts. Note, that the original ROOT functions only support bool cuts, but HarryPlotter modifies this to support also float weight. HarryPlotter creates files called `proxy_*` in the current directory, which can only be deleted after the last plot in a given HarryPlotter (multiplot) run is finished. This is currently not so easy to implement and therefore files have to be deleted manually afterwards (`rm proxy_*`).

See [entry in introduction page](https://github.com/artus-analysis/Artus/wiki/Tutorial-I:-Introduction#proxies) for a first example. 



## Graphs


# Loading histograms, graphs, functions from ROOT files

### Binning options

