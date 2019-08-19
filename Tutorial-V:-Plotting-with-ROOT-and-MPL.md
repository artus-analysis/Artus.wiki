*This tutorial is based on the ROOT files generated in the [first step](https://github.com/artus-analysis/Artus/wiki/Tutorial-I:-Introduction#create-root-files-for-testing-purposes).*

There are three important plotting modules in HarryPlotter: `PlotRoot`, `PlotMpl` and `ExportRoot`. The first two generate plots using either ROOT or matplotlib functionallity. The corresponding options and settings are compared in this tutorial side-by-side. The latter module is used to write ROOT objects, that have been generated during a HarryPlotter run into ROOT files.

# Drawing options for different ROOT objects

## Histograms



* ### Filled 1D histogram
	```bash
	harry.py --plot-modules PlotRoot -m HIST -i gaussians3.root -f gaussians1 -x var0
	harry.py --plot-modules PlotMpl -m bar -i gaussians3.root -f gaussians1 -x var0
	```
	[<img src="plots/histogram_1d_filled_root.png" alt="plots/histogram_1d_filled_root.png" width="48%"/>](plots/histogram_1d_filled_root.json)
	[<img src="plots/histogram_1d_filled_mpl.png" alt="plots/histogram_1d_filled_mpl.png" width="48%"/>](plots/histogram_1d_filled_mpl.json)

* ### 1D histogram as line
	```bash
	harry.py --plot-modules PlotRoot -m LINE -i gaussians3.root -f gaussians1 -x var0
	# harry.py --plot-modules PlotMpl <options> -i gaussians3.root -f gaussians1 -x var0
	```
	[<img src="plots/histogram_1d_line_root.png" alt="plots/histogram_1d_line_root.png" width="48%"/>](plots/histogram_1d_line_root.json)
	[<img src="plots/histogram_1d_line_mpl.png" alt="plots/histogram_1d_line_mpl.png" width="48%"/>](plots/histogram_1d_line_mpl.json)

* ### 1D histogram with points and error bars
	```bash
	harry.py --plot-modules PlotRoot -m E -i gaussians3.root -f gaussians1 -x var0
	harry.py --plot-modules PlotMpl -m o -i gaussians3.root -f gaussians1 -x var0
	```
	[<img src="plots/histogram_1d_errorbar_root.png" alt="plots/histogram_1d_errorbar_root.png" width="48%"/>](plots/histogram_1d_errorbar_root.json)
	[<img src="plots/histogram_1d_errorbar_mpl.png" alt="plots/histogram_1d_errorbar_mpl.png" width="48%"/>](plots/histogram_1d_errorbar_mpl.json)

* ### Stacking of 1D histograms
	Stacking of histograms is controlled via the option `--stacks`, *which is a plotting and not an input option*. For each object to be plotted it takes an arbitrary string naming the stack(s). Objects with the same stack name are stacked. This option is independent of the actual plotting backend, namely `PlotRoot` and `PlotMpl`.
	
	```bash
	harry.py --stacks stack1 stack1 stack1 stack2 stack3 -i gaussians3.root -f gaussians1 -x var0 --scale-factors 0.5 0.3 0.2 1.0 0.4 --plot-modules PlotRoot -m HIST HIST HIST E LINE --labels "Scale 0.5" "Scale 0.3" "Scale 0.2" "Scale 1.0" "Scale 0.4" --legend-markers F F F ELP L --legend 0.2 0.6 0.5 0.9
	harry.py --stacks stack1 stack1 stack1 stack2 stack3 -i gaussians3.root -f gaussians1 -x var0 --scale-factors 0.5 0.3 0.2 1.0 0.4 --plot-modules PlotMpl -m bar bar bar o o --labels "Scale 0.5" "Scale 0.3" "Scale 0.2" "Scale 1.0" "Scale 0.4" --legend best
	```
	[<img src="plots/histograms_1d_stack_root.png" alt="plots/histograms_1d_stack_root.png" width="48%"/>](plots/histograms_1d_stack_root.json)
	[<img src="plots/histograms_1d_stack_mpl.png" alt="plots/histograms_1d_stack_mpl.png" width="48%"/>](plots/histograms_1d_stack_mpl.json)

* ### 2D histograms
	```bash
	harry.py --plot-modules PlotRoot -m COLZ -i gaussians3.root -f gaussians1 -x var0 -y var1
	harry.py --plot-modules PlotMpl --colormap -i gaussians3.root -f gaussians1 -x var0 -y var1
	```
	[<img src="plots/histogram_2d_colormap_root.png" alt="plots/histogram_2d_colormap_root.png" width="48%"/>](plots/histogram_2d_colormap_root.json)
	[<img src="plots/histogram_2d_colormap_mpl.png" alt="plots/histogram_2d_colormap_mpl.png" width="48%"/>](plots/histogram_2d_colormap_mpl.json)

## Drawing Graphs

* ### 1D Graphs as points with error bars
	```bash
	harry.py --plot-modules PlotRoot -m P -i gaussians3.root -f gaussians1 -x Entry$:0.3 -y "var0:sqrt(abs(var0))" --tree-draw-options TGraphErrors -w "Entry$ < 20"
	harry.py --plot-modules PlotMpl -m o -i gaussians3.root -f gaussians1 -x Entry$:0.3 -y "var0:sqrt(abs(var0))" --tree-draw-options TGraphErrors -w "Entry$ < 20"
	```
	[<img src="plots/graph_1d_errobar_root.png" alt="plots/graph_1d_errobar_root.png" width="48%"/>](plots/graph_1d_errobar_root.json)
	[<img src="plots/graph_1d_errobar_mpl.png" alt="plots/graph_1d_errobar_mpl.png" width="48%"/>](plots/graph_1d_errobar_mpl.json)

* ### 1D Graphs as lines
	```bash
	harry.py --plot-modules PlotRoot -m L -i gaussians3.root -f gaussians1 -x Entry$ -y var0 --tree-draw-options TGraph -w "Entry$ < 20"
	harry.py --plot-modules PlotMpl --line-styles - -i gaussians3.root -f gaussians1 -x Entry$ -y var0 --tree-draw-options TGraph -w "Entry$ < 20"
	```
	[<img src="plots/graph_1d_line_root.png" alt="plots/graph_1d_line_root.png" width="48%"/>](plots/graph_1d_line_root.json)
	[<img src="plots/graph_1d_line_mpl.png" alt="plots/graph_1d_line_mpl.png" width="48%"/>](plots/graph_1d_line_mpl.json)

## Drawing Functions

* ### 1D functions as lines
	```bash
	harry.py --plot-modules PlotRoot -m L --input-modules InputInteractive -x "x^2" --x-bins 100,-10,10
	# harry.py --plot-modules PlotMpl <options> --input-modules InputInteractive -x "x^2" --x-bins 100,-10,10
	```
	[<img src="plots/function_1d_line_root.png" alt="plots/function_1d_line_root.png" width="48%"/>](plots/function_1d_line_root.json)
	[<img src="plots/function_1d_line_mpl.png" alt="plots/function_1d_line_mpl.png" width="48%"/>](plots/function_1d_line_mpl.json)

* ### 2D functions
	```bash
	harry.py --plot-modules PlotRoot -m COLZ --input-modules InputInteractive -x "x*y" --x-bins 100,-10,10 --y-bins 100,-10,10
	# harry.py --plot-modules PlotMpl <options> --input-modules InputInteractive -x "x*y" --x-bins 100,-10,10 --y-bins 100,-10,10
	```
	[<img src="plots/function_2d_colormap_root.png" alt="plots/function_2d_colormap_root.png" width="48%"/>](plots/function_2d_colormap_root.json)
	[<img src="plots/function_2d_colormap_mpl.png" alt="plots/function_2d_colormap_mpl.png" width="48%"/>](plots/function_2d_colormap_mpl.json)
