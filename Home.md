# What is USDS?
USDS: Universal serialized data structures (or $S), a binary format which can replace XML and JSON completely. The main differences between XML and JSON are:
* Integer numbers are used instead of text names for Tags/Keys. The relationship between the numbers and the text names are defined in the "Dictionary". The dictionary can be added to a USDS document (as an option).
* There are no closing tags.
* USDS documents can only be formed according to the scheme, which is defined in the dictionary. Polymorphism and optional fields are supported.
* Numbers are stored in binary form (no text).

Why is USDS necessary, when JSON, BSON, XML, Protobuf and ASN.1 exist already?
