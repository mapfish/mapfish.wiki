[[[[PageOutline]](2)]]

[Announcement](wiki:Releases/2.1/Announcement)

##. New features & enhancements

* re-license from GPL to BSD (#608)
* correctly deal with NULL geometry values (#607)
* improve bulk inserts performance (#612)
* rely on GeoAlchemy 0.5 _within_distance implementation (#613)

For further details, see the "enhancement ticket list":https://trac.mapfish.org/trac/mapfish/query?milestone=framework.server+2.1+Release&order=priority&type=enhancement.

##. API changes

MapFish now internally relies on GeoAlchemy 0.5 _within_distance implementation (see [3757] and #613). The mapfish.sqlalchemygeom.within_distance function of MapFish 2.0 doesn't exist anymore. This change won't affect MapFish users who do not use mapfish.sqlalchemygeom.within_distance in their application code. Those who do use mapfish.sqlalchemygeom.within_distance will need to use geoalchemy.functions._within_distance instead:


from geoalchemy.functions import _within_distance as within_distance

