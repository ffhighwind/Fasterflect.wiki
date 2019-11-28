### Object Construction
| Initialization                      | 1 iterations |
| --- | --- |
| Init info                           |      0 ms |
| Init ctorInvoker                    |     13 ms |


| Tests                               | 20000 iterations | 2000000 iterations |
| --- | --- | --- |
| Direct ctor                         |      0 ms |      2 ms |
| Reflection ctor                     |      2 ms |    253 ms |
| Fasterflect ctor                    |      3 ms |    223 ms |
| Fasterflect cached ctor             |      0 ms |     13 ms |


### Field Access
| Initialization                      | 1 iterations |
| --- | --- |
| Init info                           |      0 ms |
| Init setter                         |      3 ms |
| Init getter                         |      1 ms |


| Tests                               | 20000 iterations | 2000000 iterations |
| --- | --- | --- |
| Direct set                          |      0 ms |      6 ms |
| Direct get                          |      0 ms |      3 ms |
| 'dynamic' set                       |     10 ms |     21 ms |
| 'dynamic' get                       |      1 ms |     17 ms |
| Reflection set                      |      1 ms |    161 ms |
| Reflection get                      |      1 ms |    100 ms |
| Fasterflect set                     |      3 ms |    195 ms |
| Fasterflect get                     |      2 ms |    194 ms |
| Fasterflect cached set              |      0 ms |     11 ms |
| Fasterflect cached get              |      0 ms |      7 ms |


### Static Field Access
| Initialization                      | 1 iterations |
| --- | --- |
| Init info                           |      0 ms |
| Init setter                         |      0 ms |
| Init getter                         |      0 ms |


| Tests                               | 20000 iterations | 2000000 iterations |
| --- | --- | --- |
| Direct set                          |      0 ms |      2 ms |
| Direct get                          |      0 ms |      3 ms |
| Reflection set                      |      2 ms |    211 ms |
| Reflection get                      |      1 ms |    160 ms |
| Fasterflect set                     |      2 ms |    198 ms |
| Fasterflect get                     |      2 ms |    192 ms |
| Fasterflect cached set              |      0 ms |     14 ms |
| Fasterflect cached get              |      0 ms |     11 ms |


### Property Access
| Initialization                      | 1 iterations |
| --- | --- |
| Init info                           |      0 ms |
| Init setter                         |      2 ms |
| Init getter                         |      0 ms |


| Tests                               | 20000 iterations | 2000000 iterations |
| --- | --- | --- |
| Direct set                          |      0 ms |      3 ms |
| Direct get                          |      0 ms |      3 ms |
| 'dynamic' set                       |      3 ms |     32 ms |
| 'dynamic' get                       |      1 ms |     31 ms |
| Reflection set                      |      4 ms |    389 ms |
| Reflection get                      |      2 ms |    268 ms |
| Fasterflect set                     |      2 ms |    193 ms |
| Fasterflect get                     |      2 ms |    195 ms |
| Fasterflect cached set              |      0 ms |     14 ms |
| Fasterflect cached get              |      0 ms |     12 ms |


### Static Property Access
| Initialization                      | 1 iterations |
| --- | --- |
| Init info                           |      0 ms |
| Init setter                         |      0 ms |
| Init getter                         |      0 ms |


| Tests                               | 20000 iterations | 2000000 iterations |
| --- | --- | --- |
| Direct set                          |      0 ms |      2 ms |
| Direct get                          |      0 ms |      3 ms |
| Reflection set                      |      3 ms |    373 ms |
| Reflection get                      |      2 ms |    246 ms |
| Fasterflect set                     |      2 ms |    193 ms |
| Fasterflect get                     |      2 ms |    194 ms |
| Fasterflect cached set              |      0 ms |     13 ms |
| Fasterflect cached get              |      0 ms |     10 ms |


### Method Invocation
| Initialization                      | 1 iterations |
| --- | --- |
| Init no-arg info                    |      0 ms |
| Init arg info                       |      0 ms |
| Init no-arg invoker                 |      2 ms |
| Init arg invoker                    |      0 ms |


| Tests                               | 20000 iterations | 2000000 iterations |
| --- | --- | --- |
| Direct invoke                       |      0 ms |      3 ms |
| Direct invoke (arg)                 |      0 ms |      3 ms |
| 'dynamic' invoke                    |      2 ms |     25 ms |
| 'dynamic' invoke (arg)              |      2 ms |     29 ms |
| Reflection invoke                   |      2 ms |    212 ms |
| Reflection invoke (arg)             |      3 ms |    352 ms |
| Fasterflect invoke                  |      2 ms |    198 ms |
| Fasterflect invoke (arg)            |      2 ms |    232 ms |
| Fasterflect cached invoke           |      0 ms |      8 ms |
| Fasterflect cached invoke (arg)     |      0 ms |      9 ms |


### Static Method Invocation
| Initialization                      | 1 iterations |
| --- | --- |
| Init no-arg info                    |      0 ms |
| Init arg info                       |      0 ms |
| Init no-arg invoker                 |      0 ms |
| Init arg invoker                    |      0 ms |


| Tests                               | 20000 iterations | 2000000 iterations |
| --- | --- | --- |
| Direct invoke                       |      0 ms |      2 ms |
| Direct invoke (arg)                 |      0 ms |      2 ms |
| Reflection invoke                   |      1 ms |    193 ms |
| Reflection invoke (arg)             |      3 ms |    329 ms |
| Fasterflect invoke                  |      2 ms |    196 ms |
| Fasterflect invoke (arg)            |      2 ms |    233 ms |
| Fasterflect cached invoke           |      0 ms |      6 ms |
| Fasterflect cached invoke (arg)     |      0 ms |      8 ms |


### Indexer Access
| Initialization                      | 1 iterations |
| --- | --- |
| Init setter info                    |      0 ms |
| Init getter info                    |      0 ms |
| Init setter                         |      0 ms |
| Init getter                         |      0 ms |


| Tests                               | 20000 iterations | 2000000 iterations |
| --- | --- | --- |
| Direct set                          |      0 ms |      2 ms |
| Direct get                          |      0 ms |      3 ms |
| 'dynamic' set                       |      3 ms |     29 ms |
| 'dynamic' get                       |      2 ms |     29 ms |
| Reflection set                      |      6 ms |    580 ms |
| Reflection get                      |      5 ms |    492 ms |
| Fasterflect set                     |      3 ms |    344 ms |
| Fasterflect get                     |      3 ms |    293 ms |
| Fasterflect cached set              |      0 ms |     41 ms |
| Fasterflect cached get              |      0 ms |     39 ms |


### Array Element Access
| Initialization                      | 1 iterations |
| --- | --- |
| Init setter                         |      1 ms |
| Init getter                         |      0 ms |


| Tests                               | 20000 iterations | 2000000 iterations |
| --- | --- | --- |
| Direct set                          |      0 ms |      3 ms |
| Direct get                          |      0 ms |      3 ms |
| Reflection set                      |      0 ms |     32 ms |
| Reflection get                      |      0 ms |     30 ms |
| Fasterflect set                     |      0 ms |     34 ms |
| Fasterflect get                     |      0 ms |     33 ms |
| Fasterflect cached set              |      0 ms |     13 ms |
| Fasterflect cached get              |      0 ms |     10 ms |


### Access Methods Enabled via .NET Reflection Metadata
| Initialization                      | 1 iterations |
| --- | --- |
| Init ctor info                      |      0 ms |
| Init property info                  |      0 ms |
| Init static property info           |      0 ms |
| Init field info                     |      0 ms |
| Init static field info              |      0 ms |
| Init no-arg info                    |      0 ms |
| Init arg info                       |      0 ms |
| Init static no-arg info             |      0 ms |
| Init static arg info                |      0 ms |


| Tests                               | 20000 iterations | 2000000 iterations |
| --- | --- | --- |
| --- Static Method                   |      0 ms |      3 ms |
| Direct static invoke                |      0 ms |      2 ms |
| Direct static invoke (arg)          |      0 ms |      2 ms |
| Reflection static invoke            |      2 ms |    194 ms |
| Reflection static invoke (arg)      |      3 ms |    335 ms |
| Fasterflect static invoke           |      2 ms |    199 ms |
| Fasterflect static invoke (arg)     |      3 ms |    304 ms |


### Metadata Lookup
| Initialization                      | 1 iterations |
| --- | --- |
| Init Flags                          |      0 ms |


| Tests                               | 20000 iterations | 2000000 iterations |
| --- | --- | --- |
| --- Fields                          |      0 ms |      3 ms |
| Reflection GetField                 |      0 ms |     75 ms |
| Fasterflect Field                   |      1 ms |     91 ms |
| Reflection GetFields                |      2 ms |    167 ms |
| Fasterflect Fields                  |      2 ms |    191 ms |
| Fasterflect Fields+1                |      5 ms |    317 ms |
| Fasterflect Fields+5                |      4 ms |    409 ms |
| --- Properties                      |      0 ms |      2 ms |
| Reflection GetProperty              |      1 ms |     93 ms |
| Fasterflect Property                |      1 ms |    105 ms |
| Reflection GetProperties            |      3 ms |    165 ms |
| Fasterflect Properties              |      2 ms |    171 ms |
| Fasterflect Properties+1            |      3 ms |    306 ms |
| Fasterflect Properties+5            |      4 ms |    393 ms |
| --- Members                         |      0 ms |      3 ms |
| Reflection GetMember                |      8 ms |    799 ms |
| Fasterflect Member                  |      9 ms |    816 ms |
| Reflection GetMembers               |     13 ms |   1367 ms |
| Fasterflect Members                 |     15 ms |   1510 ms |
| Fasterflect Members+1               |     24 ms |   2437 ms |
| Fasterflect Members+5               |     28 ms |   3009 ms |
| --- Methods                         |      0 ms |      3 ms |
| Reflection GetMethod                |      4 ms |    437 ms |
| Fasterflect Method                  |      5 ms |    467 ms |
| Reflection GetMethods               |      6 ms |    607 ms |
| Fasterflect Methods                 |      6 ms |    495 ms |
| Fasterflect Methods+1               |     16 ms |   1308 ms |
| Fasterflect Methods+2               |     12 ms |   1209 ms |
| Fasterflect Methods+1+1             |     10 ms |   1065 ms |
| Fasterflect Members M               |      7 ms |    701 ms |
| --- Constructors                    |      0 ms |      2 ms |
| Reflection GetConstructor           |      1 ms |    105 ms |
| Fasterflect Constructor             |      1 ms |    103 ms |
| Reflection GetConstructors          |      1 ms |    135 ms |
| Fasterflect Constructors            |      1 ms |    134 ms |