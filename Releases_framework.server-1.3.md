[[[[PageOutline]](2)]]

[Announcement](wiki:Releases/1.3/Announcement)


##. New features & enhancements

* allow providing a before_delete callback to Protocol

See the "enhancement ticket list":https://trac.mapfish.org/trac/mapfish/query?milestone=framework.server+1.3+Release&type=enhancement&order=priority.

##. Bugs

See the "defect ticket list":https://trac.mapfish.org/trac/mapfish/query?milestone=framework.server+1.3+Release&type=defect&order=priority.

##. API changes

* the before_create and before_update callbacks used to receive two arguments, the request and the feature as read from the request body. The callbacks now receive a third argument, obj, the database object to be updated. This third argument is set to None in before_create if this is an actual "create" (as opposed to "update").