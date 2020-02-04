# Test site updates

https://bmainterfacetest.azurewebsites.net/

The BMA test site has been updated with fixes from different issues, and an initial implementation of variable colour. At present this can be selected by creating a selection, right clicking, browsing selection->set fill->default/red/green/blue. This is just an interface that allows testing. The GinML import also now imports native variable colours, and the mechanism of import is more reliable.

# Colours and colour selection

Nicole has developed a palette of four additional variable colours, in pale (extracellular) and bright (intracellular) forms, plus highlights, and spent time considering how we select and change colours. This was discussed in depth in the meeting, but for the initial prototype it was decided that we will

* Add colour palette icon to the top bar

* Use colour palette icon for changing the colour of the active selection. Left clicking presents a list of available colours

* When not in selection mode, the palette displays available colours for users

* Add right clickable colour menu for variable icons, to allow users to select which colour they are dropping

Model import poses problems for models where all colours are possible (e.g. ginml).

* We don't intend to allow all colours in the BMA

* We change colour based on position in the model (i.e. intracellular vs extracellular)

* We need a highlight for each colour

The proposed solution (Nikita) was to have two classes of colours- RGB for imports and BMA for our preset palette. BMA colours would remain context sensitive, but arbitrary ones do not, whilst the highlight colour would be selected algorithmically (2 shades darker, based on Nicole's current designs, though a light alternative may also have to be found). These user added colours could be presented in the colour palette, and this could offer an approved way for users to use arbitrary colours in future.

# Additional design tasks

Nicole will plan the rationalisation of the model repository and motif library over the next few days. She further raised concerns that the order of zoom buttons may be confusing, and Ben will follow up by consulting users.