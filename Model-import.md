# matlab
- import of matlab cobra models is possible in bacarena
- [tutorial](https://gist.github.com/jotech/2ec33f33fb86a400fb40b816277f4147)
```R
readMATmod("cobra-model.mat")
```

# SBML
- sybilSBML is needed for SBML input
- currently sybilSBML is not available on CRAN because the CRAN test servers do not have the latest version of libsbml yet
- manual installation of sybilSBML (for linux):
```
wget https://www.cs.hhu.de/fileadmin/redaktion/Oeffentliche_Medien/Fakultaeten/Mathematisch-Naturwissenschaftliche_Fakultaet/Informatik/Bioinformatik/sybilSBML_3.0.5.tar.gz
R CMD INSTALL  sybilSBML_3.0.5.tar.gz
```
