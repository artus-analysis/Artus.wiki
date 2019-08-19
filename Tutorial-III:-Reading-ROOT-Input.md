*This tutorial is based on the ROOT files generated in the [first step](https://github.com/artus-analysis/Artus/wiki/Tutorial-I:-Reading-ROOT-Input-(1)#create-root-files-for-testing-purposes).*

# Fill multiple histograms from diffent inputs

* # Different files
	```bash
	harry.py -i gaussians.root gaussians1000.root -f gaussians -x var0
	```
	[<img src="plots/histograms_2files.png" alt="plots/histograms_2files.png" width="48%"/>](plots/histograms_2files.json)

* # Different trees
	```bash
	harry.py -i gaussians3.root -f gaussians1 gaussians2 -x var0
	```
	[<img src="plots/histograms_2trees.png" alt="plots/histograms_2trees.png" width="48%"/>](plots/histograms_2trees.json)

* # Different expressions
	```bash
	harry.py -i gaussians3.root -f gaussians1 -x var0 var1
	```
	[<img src="plots/histograms_2expressions.png" alt="plots/histograms_2expressions.png" width="48%"/>](plots/histograms_2expressions.json)
