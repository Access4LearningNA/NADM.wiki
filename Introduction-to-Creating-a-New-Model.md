Stuff that John, Matt and Nathan taught TQ.

Summary:
* It is just a tree (with some extra stuff).
* Build from the ground up.
* Always break out and name Complex Types (follow Venetian Blind).
* Only put reused or intentionally reusable types into common files.

Partial list of clear ground rules:
 * No element references!
 * No element groups.
 * No element lists.
 * No element unions.
 * No attribute references.
 * No attribute groups.

Desirable design practices:
* Avoid Attributes (they look confusing when converted to JSON).

Annotations:
* Characteristics:  See page 10 of the Base Architecture 3.2.
* Common Types: You should consider using useLastAnnotation on one of their leaves, any local annotations will override.
* CEDS:  Trying to find an alignment and include all the CEDS info.  However if there isn't a good fit, omit.