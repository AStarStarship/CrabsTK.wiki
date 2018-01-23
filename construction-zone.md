# Construction Zone

This wiki outlines the modules currently under construction.

## Sloth

Kabuki Slot is a utility for cleaning up source code repositories and keeping them formatted when the original repository changes. The purpose is to download a fresh source repo, strip out all the junk, updates the #include references, and formats the code using AStyle. Each module shall get a Sloth Script that starts from nothing, downloads the repo, creates a copy, and destructively edits the copy. Start with downloading each of the 3rd party APIs in KT and look at their original structure and how it differs from KT. Each module has it's own ```module_name.script``` file that should walk the Sloth through each step in the conversion.

## kabuki::hmi and kabuki::tek::Unicontroller Widgets

We are making kabuki::hmi GUI wrappers to make Touchscreen HMI Widgets. It is quite easy to switch between pages of controls with touchscreen widgets. This could be done by anyone who is moderately good with C++. One specific primary objectives is to improve the rotary knobs and sliders so they are easy to make custom controllers with a custom widget background image.
