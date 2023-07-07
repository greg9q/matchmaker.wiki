Thanks for checking out Matchmaker! This page is a collection of links for learning more. Please feel free to [contact me](https://www.ssec.wisc.edu/contact-form/?contact-name=Quinn,%20Greg) with any additional questions.

* Poster PDFs
  * The [SciPy 2023 poster](https://www.ssec.wisc.edu/~gregq/scipy2023/poster.pdf) itself (my first attempt at creating a [#betterposter](https://www.youtube.com/watch?v=SYk29tnxASs))
  * A recent ["wall of text" poster](https://www.ssec.wisc.edu/~gregq/scipy2023/2022_ams_poster.pdf) with a lot more detail on Matchmaker, from the 2022 AMS Conference on Satellite Meteorology, Oceanography, and Climatology
* As outlined on the poster, Matchmaker uses 3 stages to assemble multi-sensor satellite datasets:
  * **Orbital simulation** utilities identify when different satellites are able to view the same earth location at the same time
    * The [OrbNav web application](https://sips.ssec.wisc.edu/orbnav) can be used to try out these tools
  * **Physical collocation** finds individual observations that overlap spatially
    * Collocation tools can be installed on Linux systems via the [Collopak software package](https://www.ssec.wisc.edu/~gregq/collopak/install.html) (which also contains most of the orbital simulation tools)
  * **Match file creation** aligns and aggregates satellite datasets to facilitate easy combined use (via a unified NetCDF file that contains data from multiple sensors stored in arrays with common dimensions)
    * This is the purpose of this overarching Matchmaker project, which we are working toward making publicly available on GitHub
* Additional info
  * The [NASA VIIRS Atmosphere SIPS](https://sips.ssec.wisc.edu/) project supports Matchmaker development and uses it for data product development, validation, and monitoring
  * Matchmaker uses Dask Array's [vectorized indexing](https://docs.dask.org/en/stable/generated/dask.array.Array.vindex.html), and we've [contributed a PR](https://github.com/dask/dask/pull/10237) that significantly improves performance for large scale indexing operations
