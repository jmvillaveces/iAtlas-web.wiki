[[images/Screen Shot.png]]

The Interaction Atlas (iAtlas) is a web-based application for visualizing molecular interaction networks. It provides several visual and analysis algorithms and is able to build networks from several public databases as well as SIF and tabulated files.

#Index
* [Import Data] (https://github.com/jmvillaveces/iAtlas-web/wiki#import-data)
* [Layouts] (https://github.com/jmvillaveces/iAtlas-web/wiki#layouts)
* [Visual Properties] (https://github.com/jmvillaveces/iAtlas-web/wiki#visual-properties)
* [Community Detection] (https://github.com/jmvillaveces/iAtlas-web/wiki#community-detection)
* [Pathway Enrichment] (https://github.com/jmvillaveces/iAtlas-web/wiki#pathway-enrichment-analysis)

#Import Data
iAtlas is able to import data from three different sources:

##From Public Databases
1. Click the import button.
1. Select the database to import data from.
1. Add a list of comma separated identifiers or a well defined [MIQL] (http://www.nature.com/nmeth/journal/v8/n7/full/nmeth.1637.html) query.
1. Click the update button.

##From SIF Files
Lines in a SIF file specify a source node, a relationship type (or edge type), and one or more target nodes. More information [here] (http://wiki.cytoscape.org/Cytoscape_User_Manual/Network_Formats). 

1. Click the import button.
1. Select the 'From SIF File' tab.
1. Choose the file to upload.
1. Click the update button.

##From Tabulated Files
A pair of tab separated files, one for nodes and another for interactions where the first column in the nodes file corresponds to a unique identifier and subsequent columns represent node properties (e.g. alternative identifiers). While the interactions file defines connections between two nodes using the first and second columns to demark the interacting partners unique identifier. As with the nodes file, subsequent columns are optional and correspond to interaction properties (e.g. evidence score, interaction type and detection method).

1. Click the import button.
1. Select the 'From Tabulated Files' tab.
1. Choose the files to upload.
1. Click the update button.

#Layouts
Layout algorithms shape the graph in accordance to different metrics. The Layout menu allows users to choose a layout.

[[images/layouts.gif]]

#Visual Properties
Visual properties can be tweaked by applying mappers to network data attributes. Three kinds of mappers are supported:

1. **Direct**: takes the value of a given network data attribute and applies it directly to a visual property.
1. **Transform**: creates a linear mapping taking the minimum and maximum value of the selected data attribute. This feature can only be applied to numerical properties.
1. **Discrete**: allows the user to manually set visual properties for a given data attribute.

In order to apply a visual style, please follow the steps bellow:

1. Click the settings button
1. Select the set of properties you want to set (General, Node, Edge).
1. Click the configuration button
1. Select the attribute and mapping type
1. If needed, input the mapping values
1. Click ok

[[images/visual.gif]]

#Community Detection
iAtlas use [jLouvain](https://github.com/upphiminn/jLouvain) to detect communities within the graph. In order to use this feature, just click the community detection button.

[[images/community.gif]]

#Pathway Enrichment Analysis
[Reactome] (https://www.reactome.org) is used to perform a pathway enrichment analysis and the 20 most statistically significant pathways present in the current network are displayed.

[[images/pathway.gif]]