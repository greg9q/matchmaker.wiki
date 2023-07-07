# SciPy 2023 Poster Resources

Thanks for checking out Matchmaker! This page is a collection of links for learning more. Please feel free to [contact me](https://www.ssec.wisc.edu/contact-form/?contact-name=Quinn,%20Greg) with any additional questions.

* Poster links
  * The poster (my first attempt at creating a #betterposter)
  * Another recent Matchmaker poster (a "wall of text" poster with a lot more detail)
* As outlined on the poster, Matchmaker uses 3 stages to assemble multi-sensor satellite datasets:
  * **Orbital simulation** utilities identify when different satellites are able to view the same earth location at the same time
    * The OrbNav web application can be used to try out these tools
  * **Physical collocation** finds individual observations that overlap spatially
    * Collocation tools can be installed on Linux systems via the Collopak software package (which also contains most of the orbital simulation tools)
  * **Match file creation** aligns and aggregates satellite datasets to facilitate easy combined use (via a single NetCDF file that contains data from multiple sensors stored in arrays with common dimensions)
    * This is the purpose of this overarching Matchmaker project, which we are working toward making publicly available on GitHub
* Some additional links
