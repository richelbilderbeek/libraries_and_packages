# Libraries and packages

This is Richèl Bilderbeek's collection of libraries and packages:
the ones I have written and the ones I have contributed to.
Tools can be found at [my tools page](https://richelbilderbeek.github.io/tools/).

All my libraries and packages are licenced under GPL 3.0.

Per category, ordered alphabetically.
The build and CRAN statuses can be found at [the statuses page](statuses.md).

## Libraries and packages I have written

### R packages on CRAN

#### [babette](https://docs.ropensci.org/babette/)

Control BEAST2: do a full BEAST2 workflow from R,
combining [beautier](#beautier), [beastier](#beastier),
[mauricer](#mauricer) and [tracerer](#tracerer).
Peer-reviewed by [rOpenSci](https://ropensci.org/)
and published in
[Methods in Ecology and Evolution](https://doi.org/10.1111/2041-210X.13032).

- [CRAN page](https://CRAN.R-project.org/package=babette)
- [GitHub repository](https://github.com/ropensci/babette)

#### [beastier](https://docs.ropensci.org/beastier/)

Call BEAST2 from R.

- [CRAN page](https://CRAN.R-project.org/package=beastier)
- [GitHub repository](https://github.com/ropensci/beastier)

#### [beautier](https://docs.ropensci.org/beautier/)

BEAUti from R: create BEAST2 input files using R function calls.

- [CRAN page](https://CRAN.R-project.org/package=beautier)
- [GitHub repository](https://github.com/ropensci/beautier)

#### [mauricer](https://docs.ropensci.org/mauricer/)

Work with BEAST2 packages from R.

- [CRAN page](https://CRAN.R-project.org/package=mauricer)
- [GitHub repository](https://github.com/ropensci/mauricer)

#### [mcbette](https://github.com/richelbilderbeek/mcbette)

Model comparison using [babette](#babette).
Published in the
[Journal of Open Source Software](https://doi.org/10.21105/joss.02762).

- [CRAN page](https://CRAN.R-project.org/package=mcbette)
- [GitHub repository](https://github.com/richelbilderbeek/mcbette)

#### [mhcnuggetsr](https://github.com/richelbilderbeek/mhcnuggetsr)

Call MHCnuggets, a Python tool to predict MHC class I and II epitopes,
from R.

- [CRAN page](https://CRAN.R-project.org/package=mhcnuggetsr)
- [GitHub repository](https://github.com/richelbilderbeek/mhcnuggetsr)

#### [netmhc2pan](https://github.com/richelbilderbeek/netmhc2pan)

Call NetMHCIIpan, a tool to predict the binding strength
of a peptide to an MHC-II molecule, from R.

- [CRAN page](https://CRAN.R-project.org/package=netmhc2pan)
- [GitHub repository](https://github.com/richelbilderbeek/netmhc2pan)

#### [pureseqtmr](https://github.com/richelbilderbeek/pureseqtmr)

Predict transmembrane protein topology
by calling PureseqTM from R.

- [CRAN page](https://CRAN.R-project.org/package=pureseqtmr)
- [GitHub repository](https://github.com/richelbilderbeek/pureseqtmr)

#### [tracerer](https://docs.ropensci.org/tracerer/)

Tracer from R: parse and analyse BEAST2 output files.

- [CRAN page](https://CRAN.R-project.org/package=tracerer)
- [GitHub repository](https://github.com/ropensci/tracerer)

### R packages on GitHub

#### [beastierinstall](https://richelbilderbeek.github.io/beastierinstall/)

Install and uninstall BEAST2.
Not on CRAN, as CRAN policy forbids [beastier](#beastier) to do this.

- [GitHub repository](https://github.com/richelbilderbeek/beastierinstall)

#### [mauricerinstall](https://richelbilderbeek.github.io/mauricerinstall/)

Install and uninstall BEAST2 packages.
Not on CRAN, as CRAN policy forbids [mauricer](#mauricer) to do this.

- [GitHub repository](https://github.com/richelbilderbeek/mauricerinstall)

#### [pirouette](https://richelbilderbeek.github.io/pirouette/)

Quantify the impact of an inference model in Bayesian phylogenetics.
Published in
[Methods in Ecology and Evolution](https://doi.org/10.1111/2041-210X.13514).

- [GitHub repository](https://github.com/richelbilderbeek/pirouette)

#### [plinkr](https://richelbilderbeek.github.io/plinkr/)

Call PLINK from R.

- [GitHub repository](https://github.com/richelbilderbeek/plinkr)

#### [raket](https://richelbilderbeek.github.io/raket/)

Experiment that uses [pirouette](#pirouette).

- [GitHub repository](https://github.com/richelbilderbeek/raket)

#### [ribir](https://richelbilderbeek.github.io/ribir/)

My personal R package, with a collection of my personal code snippets.

- [GitHub repository](https://github.com/richelbilderbeek/ribir)

#### [scoreto](https://richelbilderbeek.github.io/scoreto/)

Get an overview of all resources relevant for SCoRe,
used in
[the SCoRe user documentation](https://nbisweden.github.io/SCoRe_user_doc/).

- [GitHub repository](https://github.com/richelbilderbeek/scoreto)

#### [tessr](https://richelbilderbeek.github.io/tessr/)

Get the upcoming events of [TeSS](https://tess.elixir-europe.org/events),
the ELIXIR Training e-Support System.

- [GitHub repository](https://github.com/richelbilderbeek/tessr)

#### [tiebeaur](https://richelbilderbeek.github.io/tiebeaur/)

Create an inference model from a BEAST2 input (`.xml`) file.
Experimental.

- [GitHub repository](https://github.com/richelbilderbeek/tiebeaur)

#### [tmhmm](https://richelbilderbeek.github.io/tmhmm/)

Call TMHMM, a tool to predict transmembrane helices, from R.

- [GitHub repository](https://github.com/richelbilderbeek/tmhmm)

## Libraries and packages I have contributed to

- [DAISIE](https://github.com/rsetienne/DAISIE):
  Dynamical Assembly of Islands by Speciation, Immigration and Extinction
- [GenomeAdmixR](https://github.com/thijsjanzen/GenomeAdmixR):
  simulate admixture of genomes
- [markovchain](https://github.com/spedygiorgio/markovchain):
  easy handling of discrete time Markov chains
- [nLTT](https://github.com/thijsjanzen/nLTT):
  calculate the nLTT statistic
- [Peptides](https://github.com/dosorio/Peptides):
  calculate indices and theoretical physicochemical properties
  of protein sequences
