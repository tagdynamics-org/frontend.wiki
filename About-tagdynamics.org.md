### Background on OpenStreetMap data

The raw data for [OpenStreetMap](https://openstreetmap.org) is a database containing three types of objects: nodes, ways, and relations.

- A **node** (or a point) describes a (latitude, longitude)-point on the map. This can eg. be used to show the position of a lampost.

- A **way** is a list of nodes forming a line or a closed polygon (area). Used eg. to model a road or a building outline.

- A **relation** describes a relationship between objects (nodes, ways, relations). A relation can eg. be used to describe that turning from one road to another is not possible.

The meaning of map elements are described using key-value **tags**. For example, the tags  `{"amenity": "bench", "backrest": "yes"}` could specify that a node is a bench. 

All map elements on the OSM are **versioned** and **timestamped**. So each edit creates a new version of a map element with updated data. Similarly, objects are **deleted** by creating a new version with a visible flag set to false. Thus, any changes or deletes can be reverted.

### Tags on the OpenStreetMap

Tags like `{"amenity": "bench", "backrest": "yes"}` can be entered free-form and are not enforced by any standard or UI. The OSM wiki does list common tags and their intended use. For an example directory, see eg. [OSM-wiki](https://wiki.openstreetmap.org/wiki/Key:amenity). However, such documentation may not exist for all tags. Or it may be dated, incomplete or unclear when compared to how tags are actually used. 

The [TagInfo](https://taginfo.openstreetmap.org/) website gives various tag statistics based on the latest snapshot of OpenStreetMap. However, as demonstrated in my 12/2015 [blog post](http://matiasdahl.iki.fi/2015/finding-related-amenity-tags-on-the-openstreetmap), more refined analyses can be done if one use the full history of the OSM data. In this blog post I studied tag transitions among `amentiy` tags. For example, if an `amenity=cafe`-tag is edited into an `amenity=bar`-tag this likely implies that there is some relation between the tags. By mining all the transitions in the OSM history one can find the tag transitions that occur most commonly and draw graphs as shown below:

![](http://matiasdahl.iki.fi/assets/2015/finding-related-amenity-tags-on-the-openstreetmap/osm-strong-crop.png)

(This image is from the blog post linked above, and this used data from the OSM project as of 8/2015, © OpenStreetMap contributors. The OSM data is available under the ODbL. Further details, and the codes for drawing the graph can be found from the blog post.)

### Motivation for tagdynamics.org

The purpose of tagdynamics.org is to extend the analysis from the above blog post to include all reasonable tags (and not just amenity tags). Currently the analysis include the following tags: `amenity, barrier, building, highway, landuse, leisure, man_made, natural, railway, shop, sport, surface, tourism.` 
These are all categorical tags in the sense that they describe what something is. For example, the list does not include any address tags (eg. like addr:housenumber). Even if there are over 1M map elements with house number 1, this criterion does not define a reasonable category of objects on the OSM like, say, map elements with building=greenhouse would do. Moreover, tagdynamics is also written so that it can easily be updated when new data dumps become available. 

Possible uses for this could be:

 - The images above show relationships between various tags related to health care and eating. Understanding such groups is useful when maintaining tag usage guidelines. 
 - Moreover, understanding how tags group together would be useful when designing mapping UIs. In particular, for mobile mapping it is not reasonable for users to reference the OSM-wiki. Instead the mapping tool's UI should ideally have reasonable hierarchical menus for selecting tags for a map element.
 - Understanding tag groups is also useful for map rendering and search. For example, if two tags mean almost the same thing, they might be rendered on a map with the same symbol. Similarly, if someone  searches for `restaurant`, valid hits could also include the other food related tags found in the above graph.
 - Automatic/Semi-automatic correction of typos/language errors. For example, if we know that (see this [tagdynamics page](http://tagdynamics.org/transitions?amenity=waste_basket)) that most [`amenity=waste_bin`](https://taginfo.openstreetmap.org/tags/amenity=waste_bin)-tags have transitioned into [`amenity=waste_basket`](https://taginfo.openstreetmap.org/tags/amenity=waste_basket)-tags we could semiautomatically search-replace and fix such tagging errors also in the future. Or, such replacement rules could even be included in the mapping tools.

-----

Any comments/ideas (or contributions) are very welcome.

### Related work

 - [Taginfo](https://taginfo.openstreetmap.org/)
 - [OSM analytics](http://osm-analytics.org/#/)
 - [original blog post](http://matiasdahl.iki.fi/2015/finding-related-amenity-tags-on-the-openstreetmap)

### License

Almost [all the codes](https://github.com/tagdynamics-org) for tagdynamics.org are released under the MIT license. I am currently investigating how to also release the [last component](https://github.com/tagdynamics-org/backend) (which is based on a CC0 licensed template) under the MIT license. 