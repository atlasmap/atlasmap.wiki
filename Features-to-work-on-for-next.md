* Standalone
  * [#292](https://github.com/atlasmap/atlasmap/issues/292) - Support uploading document schema
  * [#377](https://github.com/atlasmap/atlasmap/issues/377) - Support exporting mapping definition file in standalone UI

* Transformation / FieldAction
  * [#244](https://github.com/atlasmap/atlasmap/issues/244) - Replace combine/separate mappings with ability to group source/target fields
  * [#338](https://github.com/atlasmap/atlasmap/issues/338) - Allow field actions to receive whole collection
  * [#278](https://github.com/atlasmap/atlasmap/issues/278) - Enable source side transformation

* Collection
  * [#142](https://github.com/atlasmap/atlasmap/issues/142) - Support Collection.MAP (like java.util.Map)
  * [#63](https://github.com/atlasmap/atlasmap/issues/63) - Allow Collection as a Document root
  * [#9](https://github.com/atlasmap/atlasmap/issues/9) - Support atlas primitive types like STRING as a Document root

* Technical Debt
  * Refactor UI code to centralize state management (Introduce Redux?)
    * This has been already a problem, fixing a bug in some place causes some breaks in another place due to spaghetti state handling, e.g. linemachine

* Misc
  * [#68](https://github.com/atlasmap/atlasmap/issues/68) - Make it OSGi ready, test running on karaf
  * Maintain desktop app (electron distribution)
  * Integrate with Eclipse? Could electron distribution be integrated with Eclipse project?
  * Improve www.atlasmap.io website
    * Just launched with a plain text "Coming Soon..."
  * Contribute camel-atlasmap to upstream?