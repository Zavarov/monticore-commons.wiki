# JSON 

In order to avoid the built-in serialization provided by Java, an additional way of storing objects as JSON files is available. Those files contain all attributes of a class, as well as all superclasses, and their corresponding values.

Possible stereotypes are supported for attributes:
* `key` Allows to assign an arbitrary label for the serialized value. By default, the variable name is used as an unique identifier, but it might be necessary for certain situations. For example when the JSON file is provided by an external program.
* `ignored` Indicates that a variable shall not be serialized.