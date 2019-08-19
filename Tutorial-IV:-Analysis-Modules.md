*This tutorial is based on the ROOT files generated in the [first step](https://github.com/artus-analysis/Artus/wiki/Tutorial-I:-Introduction#create-root-files-for-testing-purposes).*

# Preparation

## Fast creation of dummy inputs for testing

The input module `InputInteractive` can create ROOT histogram, graph and function objects on the fly without any need for complicated input files. These objects are ideal for quickly checking the implementation and usage of analysis modules. They might be less useful for real scientific work. The module is steered with a minimal set of parameters

 - `-x/y/z` or `--x/y/z-expressions`
 - `--x/y/z-bins`
 - `--x/y/z-errors`
 - `--x/y-errors-up`
 - `-w` or `--weights`
 - `--scale-factors`

and their values [define the mode](https://github.com/artus-analysis/Artus/blob/master/HarryPlotter/python/input_modules/inputinteractive.py#L128-L137) of the module for a given input.

### Histograms

Histograms are created if `--x-bins` is provided and the value of `-x` contains more than one element (split by whitespaces).

- 1D
	```bash
	harry.py --input-modules InputInteractive --x-bins 3,0.5,3.5 -x "1 2 3 2 1 2 3" "2 1 2" -m LINE
	harry.py --input-modules InputInteractive --x-bins 3,0.5,3.5 -x "1 2 3 2 1" -w "0.5 1 2 0.5 1" -m E
	harry.py --input-modules InputInteractive --x-bins 3,0.5,3.5 -x "1 2 3" -y "3 2 1" --y-errors "2 1 0.5" -m E
	```
	[<img src="plots/dummy_histogram_1d_fill.png" alt="plots/dummy_histogram_1d_fill.png" width="32%"/>](plots/dummy_histogram_1d_fill.json)
	[<img src="plots/dummy_histogram_1d_weights.png" alt="plots/dummy_histogram_1d_weights.png" width="32%"/>](plots/dummy_histogram_1d_weights.json)
	[<img src="plots/dummy_histogram_1d_bin_contents.png" alt="plots/dummy_histogram_1d_bin_contents.png" width="32%"/>](plots/dummy_histogram_1d_bin_contents.json)

- 2D
	```bash
	harry.py --input-modules InputInteractive --x-bins 2,0.5,2.5 --y-bins 2,0.5,2.5 -x "1 1 2 2 2" -y "1 1 1 2 2" -w "1 1 1 1 0.5"
	harry.py --input-modules InputInteractive --x-bins 2,0.5,2.5 --y-bins 2,0.5,2.5 -x "1 1 2 2" -y "1 2 1 2" -z "1 2 3 4"
	```
	[<img src="plots/dummy_histogram_2d_fill.png" alt="plots/dummy_histogram_2d_fill.png" width="48%"/>](plots/dummy_histogram_2d_fill.json)
	[<img src="plots/dummy_histogram_2d_bin_contents.png" alt="plots/dummy_histogram_2d_bin_contents.png" width="48%"/>](plots/dummy_histogram_2d_bin_contents.json)

- 3D: This module can fill 3D histograms in an analog way, but HarryPlotter is ont (yet) optimised for the display of 3D objects. However, these histograms can make sense in studies with further processing such as projections on one or two axes.

### Graphs

### Functions


# Commonly used analysis modules

All available analysis modules are shown with
```bash
harry.py --list-available-modules
harry.py --li # the python argument parser completes long arguments in case the mapping is unique
```

## Normalisation of histograms

## Ratios of histograms

## Sum of histograms

## Fitting functions to histograms

## Efficiencies and cuts


# Implementing new analysis modules

## Accessing Inputs

## Saving outputs

## Customizations

