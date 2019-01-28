**Data Analyser**

The Data Analyser is a web application for experimenting with data analytics methods on a loaded dataset. As a tool it is strongly associated with the Data Lake and Data Analytics. The application uses html and css for the user interface, while utilising JavaScript for calling the needed services.

The current version of this tool supports the [k-means](https://en.wikipedia.org/wiki/K-means_clustering) clustering method, the [Local Outlier Factor](https://en.wikipedia.org/wiki/Local_outlier_factor) method for anomaly detection and some other simple feature extraction methods. These methods are accessible through web services that are deployed on a remore server infrastructure.

The input for all these methods is file in [JSON](https://www.json.org/) format and the results can be exported by the user in one of the following formats:
* [CSV](https://en.wikipedia.org/wiki/Comma-separated_values)
* JSON
* NVD3 JSON (it is JSON with a bit modified structure, in order to be readily used in visualizations using the NVD3 library).

There is ***manual*** folder that contains guidelines of how to use the application. Morevoer, in the ***manual/datafiles*** folder there are input files that can be used as example.

In order to deploy this application the easiest way is to install [XAMPP](https://www.apachefriends.org/index.html) and then copy the source code to the *c:\xampp\htdocs\ *(or whichever directory you installed XAMPP in).

