The software has a DOI via zenodo:

> Julian Held (2024) OES-toolbox: v0.3.2 https://doi.org/10.5281/zenodo.13986865


Please make sure to cite all appropriate sources when publishing results obtained using the software.

What source to cite depends on which functionality you are using:

## Emission Line Identification
The identification tab uses [owlspec](https://github.com/mimurrayy/owl) to fetch the data listed by the [NIST Atomic Spectra Database](https://physics.nist.gov/asd). These can be cited as follows:

- Julian Held: (2024) owl spectroscopic library (v0.3.0) [https://doi.org/10.5281/zenodo.11002438](https://doi.org/10.5281/zenodo.11002438)
- Kramida, A., Ralchenko, Yu., Reader, J. and [NIST ASD Team](https://physics.nist.gov/PhysRefData/ASD/index.html#Team) (2023). _NIST Atomic Spectra Database_ (version 5.11). Available: [https://physics.nist.gov/asd](https://physics.nist.gov/asd) [Sat Apr 20 2024]. National Institute of Standards and Technology, Gaithersburg, MD. DOI: [https://doi.org/10.18434/T4W30F](https://doi.org/10.18434/T4W30F)

Up to date citation information for NIST ASD is provided here: https://physics.nist.gov/PhysRefData/ASD/Html/verhist.shtml 

## Molecular Bands
The molecules tab uses [Moose](https://github.com/AntoineTUE/Moose) for spectra simulation, which in turn relies on database from [MassiveOES](https://bitbucket.org/OES_muni/massiveoes). Please consider citing i) Moose, ii) MassiveOES and iii) the original source of the data when publishing simulation results. The 'identification only' section uses data from [LIFBASE](https://www.sri.com/platform/lifbase-spectroscopy-tool/).

### Moose
- Salden, A. (2024). AntoineTUE/Moose: Molecular optical emission spectroscopy for Python (v0.2.0). Zenodo. https://doi.org/10.5281/zenodo.10454340

### MassiveOES
- Voráč, J., Kusýn, L., Synek, P. (2019) Deducing rotational quantum-state distributions from overlapping molecular spectra. [*Review of Scientific Instruments* 90, 123102](https://doi.org/10.1063/1.5128455).
- Voráč, J., Synek, P., Potočňáková, L., Hnilica, J., & Kudrle, V. (2017) Batch processing of overlapping molecular spectra as a tool for spatio-temporal diagnostics of power modulated microwave plasma jet. [*Plasma Sources Science and Technology*, 26(2), 025010.](https://doi.org/10.1088/1361-6595/aa51f0)
- Voráč, J., Synek, P., Procházka, V., & Hoder, T., (2017) State-by-state emission spectra fitting for non-equilibrium plasmas: OH spectra of surface barrier discharge at argon/water interface. [*Journal of Physics D: Applied Physics*, 50(29), 294002 ](https://doi.org/10.1088/1361-6463/aa7570). 

### Original Data

| Database | Source | DOI |
| --- | --- | --- |
| OH AX |J. Luque and D.R. Crosley, J. Chem. Phys., 109, 439 (1998) | <https://dx.doi.org/10.1088/0022-3727/39/17/015> |
| OH AX | L.R. Williams and D.R. Crosley, J. Chem. Phys, 104, 6507 (1996) | <https://doi.org/10.1063/1.471371> |
| N<sub>2</sub><sup>+</sup> BX |  J. Luque and D.R. Crosley, “LIFBASE: Database and Spectral Simulation Program (Version 1.5) ”, SRI International Report MP 99-009 (1999). |  |
| NH AX | Western C 2016 PGOPHER—a program for simulating rotational structure, Version 9.0.100, University of Bristol |  |
| NH AX |  Ram R and Bernath P 2010 J. Mol. Spectrosc. 260 115–9 | <https://doi.org/10.1016/j.jms.2010.01.006> |
| NH AX | Lents J 1973 J. Quant. Spectrosc. Radiat. Transfer 13 297–310 | <https://doi.org/10.1016/0022-4073(73)90061-7> |
| NH AX  | Seong J, Park J K and Sun H 1994 Chem. Phys. Lett. 228 443–50 | <https://doi.org/10.1016/j.jms.2010.01.006> |
| NO BX | J. Luque and D.R. Crosley, “LIFBASE: Database and Spectral Simulation Program (Version 1.5) ”, SRI International Report MP 99-009 (1999). |  |
| N<sub>2</sub> CB | Nassar H, Pellerin S, Musiol K, Martinie O, Pellerin N and Cormier J 2004. Phys. D: Appl. Phys. 37 1904 | <https://doi.org/10.1088/0022-3727/37/14/005> |
| N<sub>2</sub> CB | Laux C O and Kruger C H 1992 J. Quant. Spectrosc. Radiat. Transfer 48 9–24 | <https://doi.org/10.1016/0022-4073(92)90003-M> |
| N<sub>2</sub> CB | Faure G and Shko’nik S 1998 J. Phys. D: Appl. Phys. 31 1212 | <https://doi.org/10.1088/0022-3727/31/10/013> |
| C<sub>2</sub> Swan | James S.A. Brooke and Peter F. Bernath and Timothy W. Schmidt and George B. Bacskay; Journal of Quantitative Spectroscopy and Radiative Transfer; 2013 | <https://doi.org/10.1016/j.jqsrt.2013.02.025> |
| C<sub>2</sub> Swan | Carbone, Emile and D'Isa, Federico and Hecimovic, Ante and Fantz, Ursel; PSST; 2020; | <https://doi.org/10.1088/1361-6595/ab74b4> |

### LIFBASE
- J. Luque and D.R. Crosley, “LIFBASE: Database and Spectral Simulation Program (Version 1.5) ”, SRI International Report MP 99-009 (1999).


## Continuum Radiation
The 'continuum' tab uses the equations from [Kunze's excellent book on plasma spectroscopy](https://link.springer.com/book/10.1007/978-3-642-02233-3):
- Kunze H-J: 2009 Introduction to plasma spectroscopy (Berlin ; New York: Springer)

