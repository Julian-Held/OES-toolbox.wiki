The line identification module can - unsurprisingly - be used to identify emission lines. This is done by comparison between the measured spectrum and the position and intensity of spectral lines according to the [NIST atomic spectra database](https://physics.nist.gov/PhysRefData/ASD/lines_form.html) (NIST asd). 

The spectra fetched from the NIST asd are selected via text input at the top of the module. Spectroscopic notation is used, which means that the element is selected by its chemical symbol (i.e. `Ar` for Argon or `Fe` for Iron) followed by a space and then a Roman numeral indicating the ionization state (e.g. `Ar I` for argon neutrals, or `Ti III` for titanium doubly charged ions). Multiple ionization states can be selected at once by separating them with a minus sign (i.e. `Ar I-IV` for all lines of argon neutrals and ions with charge states 1 to 3). Multiple emitters can be chained together using a comma (e.g. `Ar I, Ti II` selects lines of argon neutrals and lines of titanium singly charged ions together).

From the line position and the relative intensity tabulated in the NIST asd, a stick spectrum is calculated that can be compared to the experimental data to identify the lines. For example, the screenshot below clearly shows that the leftmost line is the emission of hydrogen neutrals, while the rest corresponds to argon neutrals.

![line-ident](https://github.com/user-attachments/assets/d71d4dc6-5b4a-4797-80e4-524b01d9568a)

Instead of using the relative intensity values tabulated by the NIST asd, the intensity can also be calculated using LTE. Changing the drop-down menu reveals an input field for the electron temperature. After changing any of the settings, pressing "Display" updates the calculated stick spectrum to the new values. Fitting the spectrum to obtain the excitation temperature is currently not supported. The library that powers this module, [owlspec](https://github.com/mimurrayy/owl) documents an [example](https://github.com/mimurrayy/owl#simulation-of-a-complete-plte-spectrum) of how to do this in simple python code.

> [!NOTE]
> When using LTE line intensities, lines for which base data ($A_{ik}$, $g_i$, $E_i$) is missing will not be shown.


The table at the bottom of the module tab shows the data obtained from NIST asd, for reference. 