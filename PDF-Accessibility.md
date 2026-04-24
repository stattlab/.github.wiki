# Accessibility 

PDFs should comply with standards that ensure all that users, including those using screen readers or keyboard navigation, can interact with the content. They require structural tags, alternative text for images, meaningful hyperlinks, and defined document language to meet accessibility standards. More information can be found [on Adobes webpage.](https://www.adobe.com/accessibility/pdf/pdf-accessibility-overview.html) We want to comply with [Web Content Accessibility Guidelines](http://www.w3.org/TR/WCAG20/) (WCAG) 2.0 ([ISO/IEC 40500:2012](http://www.iso.org/iso/iso_catalogue/catalogue_tc/catalogue_detail.htm?csnumber=58625)) and the [PDF/UA (ISO 14289-1)](http://www.iso.org/iso/catalogue_detail.htm?csnumber=54564) standard.

# Main Points 

- Figures need alternative text descriptions (100 words or so for each figure) 
- Tables should be simple and easy to navigate with tagged header lines 
- Usage of unicode-math instead of amsmath etc. 
- Usage of proper text structures like sections (`\section{}`) instead of using bare formatting (like `\large` etc.)
- many of our favorite packages (`amsmath, listings, authblk,... `) are not compatible yet! 

Remember that "compliant" doesn't need to mean "useful" - we should first aim for compliance, but then also test if it is actually useful for screen readers or keyboard navigation. 

# Information specifically for LaTeX

- [LaTeX tagging project](https://latex3.github.io/tagging-project/)
- [Overleaf Instructions](https://docs.overleaf.com/writing-and-editing/creating-accessible-pdfs)
- [List of compatible packages](https://latex3.github.io/tagging-project/tagging-status/)
- [List of example PDFs](https://github.com/latex3/tagging-project/discussions/72) 

# Testing

Testing of PDFs for accessibility standard can be done using [VeraPDF.](https://demo.verapdf.org/). One can also download a version of the tester and install it, see [here.](https://docs.verapdf.org/install/). The Adobe reader makes several mistakes with LaTeX generated pdfs. 


# PhD theses

UIUC (and other universities) require compliant PDFs for final thesis deposit, as described on the [Grad College webpage.]( https://grad.illinois.edu/academics/thesis-dissertation/thesis-updates-digital-accessibility). They provide a [LaTeX template](https://github.com/graduatecollege/uofithesis).

# Publications 

- [ArXiv](https://info.arxiv.org/about/accessible_HTML.html) automatically compiles html, which is mostly accessible 
- [JCP updated their policies](https://publishing.aip.org/resources/researchers/policies-and-ethics/accessibility/)
