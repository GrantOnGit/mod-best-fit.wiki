# Overview

The aim of the module is to improve page load times and reduce developer workload. The module automatically creates scaled image assets that correspond to the most common screen widths of end users.

## Requirements
For this to work efficiently the "src" attribute must be changed to "data-src" (or a custom attribute name can be defined in settings). This can be done automatically by the module or you can modify your code.

### Sampling / Resizing
* Automatically detect the n most common screen sizes (where n is configurable).
* Calculate the final rendered dimensions (FRD) of all image assets on each page.
* Create copies of all image assets for each breakpoint, scaled down to their FRD for that screensize.

### Processing Requests
A small javascript snippet is run immediately on page load which gets the resolution of the browser