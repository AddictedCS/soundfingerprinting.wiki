`ResultEntry` object contains a list of properties that outline the length of the track that was covered by the query.

Track A matched with the query in the following regions:
```
Track A        -------------------------------------------
                  a          b                   c
                        x             y
Matched        -------     ------           --------------
Time (sec)     0     5     7   10           15          30
```
Permitted Gap is a query configuration parameter, default value = `2.5`.

* `CoverageLength = a + b + c = 5 + 3 + 15 = 23`
* `CoverageWithPermittedGapsLength = a + x + b + c = 5 + 2 + 3 + 15 = 25`
* `DiscreteCoverageLength = a + x + b + y + c = 5 + 2 + 3 + 5 + 15 = 30`



