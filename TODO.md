- Generating errors in requests
- $idSeq, $bsonIdSeq, $nameSeq -- magic helpers or methods in fabricators (more of the Factory Girl feature set)
- Karma plugin to read fabricators
- Pass in options to `DirectiveHelper` and `compile` method
- `DomHelper#getController`
- `DomHelper.getAttr()`
- `DomHelper.getVal(selector, nth)`
- [x] Request helpers -- make it easy to `expect` or `when` a request. Will likely want to hook into Restangular and JsData to get base urls and other external information. Would prefer that tests don't include any urls so that they can be easily changed in model/resource definitions.

- [x] Resource Fabricators -- I want to create an attenuated FactoryGirl/Fabrication like system for creating basic resource fixtures that can be subjectively overwritten at creation time. Static fixture definitions (possibly with inheritance) will serve as defaults where the important parts can overrode in the test file to maintain locality of important information.

- [x] Tag first release -- there should be a tagged first release so the module can iterated on with semantic versioning or at least some semblance of versioning.

- Consider creating a jasmine matcher that looks at trimmed text toContainTrimmed()