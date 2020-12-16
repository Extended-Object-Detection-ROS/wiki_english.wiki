# Clustering
For some attributes, the exit may require additional manipulations, incl. clustering areas. For this, the package provides the appropriate functionality. Note that clustering will be applied to the output of the attribute _BEFORE_ [filters](AttributeFilters), if any.

You can add clustering to an attribute by writing a description of the method in its tag (the one in AttributeLib).
```xml
<Attribute Name="HistSkin" Type="HistColor" Histogram="histograms/Skin.yaml">    
        <Clusterization Type="FOREL" R="100" eps="10"/>
</Attribute>
```

The Clusterization tag contains the Type parameter, which is responsible for the clustering method. Currently available:
 - __FOREL__ () An algorithm for clustering objects in places of their greatest concentration. Has parameters:
   - __R__ (double, default: 0) Cluster radius.
   - __eps__ (double, default: 0) Acceptable convergence threshold.
