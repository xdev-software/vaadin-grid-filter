# 4.0.3
* Update to Vaadin 25.3
* Internal restructuring
* Updated dependencies

# 4.0.2
* Update to Vaadin 25.2
* Migrated resources from deprecated location
* Updated dependencies

# 4.0.1
* String are now matched NOT case-sensitive
* Search bar now uses lazy value change mode

# 4.0.0
* Added new component `GridFilterWithSearchBar`
    * Has a search bar for quick searching of strings
    * The detailed filters are not extended by default
    * A corresponding QueryParameterAdapter exists
* Updated demo

# 3.1.0
* Added `is not empty`
* Added a demo to show how custom type handling can be done

# 3.0.0
* Updated to Vaadin 25

# 2.0.3
* Updated dependencies

# 2.0.2
* Migrated deployment to _Sonatype Maven Central Portal_ [#155](https://github.com/xdev-software/standard-maven-template/issues/155)
* Updated dependencies

# 2.0.1
* Make it possible to control how filtering is applied to Grid #32
* Updated dependencies

# 2.0.0
_Reworked component_

* New customizable UI, including
  * nested filters (AND, OR, NOT)
    * depth can be limited
  * customizable operations (=,>,<,contains,is empty)
  * support for multiple value types
    * can easily be bound with Vaadin components
* Improved support for QueryParameters
* Better translation support

v1 component can now be found at https://github.com/xdev-software/vaadin-simple-grid-filter

# 1.0.0
_Initial release_
