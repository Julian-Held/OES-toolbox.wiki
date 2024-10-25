## Supported Bands

The molecules module allows the identification of some molecular band structures. For a subset of them, we support the calculation of simulated spectra (using [Moose](https://github.com/AntoineTUE/Moose)/[MassiveOES](https://bitbucket.org/OES_muni/massiveoes)) which can be fit to the data to obtain rotational and vibrational temperatures ($T_{rot}$, $T_{vib}$).

The following molecular bands are supported for fitting:
- C<sub>2</sub> Swan
- N<sub>2</sub> (C-B)
- N<sub>2</sub><sup>+</sup> (B-X)
- NH (A-X)
- NO (B-X)
- OH (A-X)

For the sake of identification, further molecular bands can be shown, but do not allow variation of $T_{rot}$ and $T_{vib}$ for the sake of fitting. These were precalculated using [LIFBASE](https://www.sri.com/platform/lifbase-spectroscopy-tool/). If you need to fit any of these molecular bands, you can use LIFBASE to do so. The following bands can be shown for identification:
- NO (A-X, C-X, D-X)
- CH (A-X, B-X, C-X)
- SiH (A-X)
- CF (A-X, B-X, C-X, D-X)
- CN (B-X)


## Usage

![molecules](https://github.com/user-attachments/assets/635116fd-b670-4dfb-b78b-95a4cb14ff74)

Select which bands you want to see and then press "Show" at the bottom to display them. By default, OES toolbox will only show those band structures that fall within the range of the experimental data. For example, if your measured spectrum ranges from 280 nm to 350 nm, but you select "NO (B-X)" to be displayed, nothing will happen since there is no NO (B-X) emission in this range. If neccesary, you can change this behavior by setting wavelength range limits or by removing the experimental spectrum from the graph view in the middle to show the entier wavelength range.

For the supported molecular bands, changing rotational and vibrational temperatures will change the calculated spectrum after pressing "Show" again. When fitting a structure, the values set in the menu are used as starting values, so it's a good idea to first adjust them to a good agreement between data and calculation. This includes the wavenegth shift at the bottom of the graph view.




