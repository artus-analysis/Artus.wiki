# Building a new analysis based on Artus/KappaAnalysis

## Step 1 - Create C++ executable

A simple C++ executable based on the Artus/KappaAnalysis has been added by the commit [a8ea4a0d](https://github.com/artus-analysis/Artus/commit/a8ea4a0d4d810d9dcd7bcb7d6cab5fd57879b2df). It uses the KappaTypes, namely the KappaEvent, KappaProduct and KappaSettings classes. Therefore it can use everything that is provided by this package. In this simple example, no easy extension is possible.

## Step 2 - Simple JSON configuration

A simple JSON configuration is added by the commit [aca57239](https://github.com/artus-analysis/Artus/commit/aca57239eefce338f66ae8a6887c8354401623ca). It runs on a file containing events of a DY MC sample, reads in the muon collections, selects well-identified muons and writes out a cutflow and muon-related quantities.
```bash
KappaAnalysisExample $CMSSW_BASE/src/Artus/KappaAnalysisExample/data/SimpleKappaExample.json
```

You can have a look at the outputs by using the next two commands, for example.
```bash
harry.py -i output.root -f tight/ntuple loose/ntuple -x leadingMuonPt [--x-bins 30,0,150 --labels tight loose -m . --line-styles - --step true --x-errors false --y-errors true]
harry.py -i output.root -f tight/muons loose/muons -x "object[0].p4.Pt()" [--x-bins 30,0,150 --labels tight loose -m . --line-styles - --step true --x-errors false --y-errors true]
```
[![plots/leadingMuonPt.png](plots/leadingMuonPt.png)](plots/leadingMuonPt.json)

## Step 3 - Derive custom event, product and settings classes

In order to be able to write custom processors on top of what the Artus core and Artus/KappaAnalysis provide, custom classes have to be drived from [EventBase](https://github.com/artus-analysis/Artus/blob/master/Core/interface/EventBase.h)/[KappaEvent](https://github.com/artus-analysis/Artus/blob/master/KappaAnalysis/interface/KappaEvent.h), [ProductBase](https://github.com/artus-analysis/Artus/blob/master/Core/interface/ProductBase.h)/[KappaProduct](https://github.com/artus-analysis/Artus/blob/master/KappaAnalysis/interface/KappaProduct.h) and [SettingsBase](https://github.com/artus-analysis/Artus/blob/master/Configuration/interface/SettingsBase.h)/[KappaSettings](https://github.com/artus-analysis/Artus/blob/master/KappaAnalysis/interface/KappaSettings.h). The new classes provided in commit [d5a5845b](https://github.com/artus-analysis/Artus/commit/d5a5845bc2dbb4f80e547c3cb952672827b484c7) are then collected in a class named KappaExampleTypes, which is then the template type for all custom processors and some other classes in the analysis-specific code. Furthermore, possible new processors are maintained by a newly created Factory, the KappaExampleFactory.

The executable is changed so that it now uses the new classes that are derived from the KappaAnalysis versions. This means, that the analysis at this stage can be executed with the same configuration as before.

## Step 4 - Add custom processors

New processors are added by the commit [948ca8cd](https://github.com/artus-analysis/Artus/commit/948ca8cd9402ede53688338a46635670677753e6). A `DiMuonSystemProducer` is added which fills the member of the product `product.m_diMuonSystem`. Two filters are added: `DiMuonMassFilter`, which reads the tag `DiMuonMassLowerCut` from the configuration and selects events above this di-muon mass cut, and `ChargeFilter`, which selects either opposite- or same-sign charged muons depending on the setting `OSMuons`. A  `DiMuonMassConsumer` is added, which fills a histogram of di-muon mass values. Similarly, the producer adds the possibility to write the di-muon system quantities to the ntuple written by the `KappaLambdaNtupleConsumer`. Then all new processors are registered in the factory.

## Step 5 - Add a more advanced JSON configuration making use of the custom processors

A new configuration based on the simple example from step 2 is provided by the commit [2a4987f1](https://github.com/artus-analysis/Artus/commit/2a4987f1bf5e5a69633d7e8b883883739c9cb8f3). It enables all new processors and sets meaningful values to the settings.
```bash
diff $CMSSW_BASE/src/Artus/KappaAnalysisExample/data/SimpleKappaExample.json $CMSSW_BASE/src/Artus/KappaAnalysisExample/data/KappaExampleWithCustomProcessors.json
```
To execute the new configuration, use the following command.
```bash
KappaAnalysisExample $CMSSW_BASE/src/Artus/KappaAnalysisExample/data/KappaExampleWithCustomProcessors.json
```
You can have a look at the outputs, especially the newly computed di-muon mass, by using the next two commands, for example.
```bash
harry.py -i output.root -f tight loose -x diMuonMass [--x-bins 30,60,120 --labels tight loose -m . --line-styles - --step true --x-errors false --y-errors true]
harry.py -i output.root -f tight/ntuple loose/ntuple -x diMuonMass [--x-bins 30,60,120 --labels tight loose -m . --line-styles - --step true --x-errors false --y-errors true]
```
[![plots/diMuonMass.png](plots/diMuonMass.png)](plots/diMuonMass.json)
