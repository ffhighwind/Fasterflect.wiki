Times are recorded in miliseconds using 2 million iterations.

### Object Construction
| Initialization                      | 1 iterations |
| --- | --- |
| Init info                           |      0 ms |
| Init ctorInvoker                    |     13 ms |


| Tests                               | 2000000 iterations |
| --- | --- |
| Direct ctor                         |      2 ms |
| Reflection ctor                     |    259 ms |
| Fasterflect ctor                    |    232 ms |
| Fasterflect cached ctor             |     18 ms |


### Field Access
| Initialization                      | 1 iterations |
| --- | --- |
| Init info                           |      0 ms |
| Init setter                         |      3 ms |
| Init getter                         |      1 ms |


| Tests                               | 2000000 iterations |
| --- | --- |
| Direct set                          |      6 ms |
| Direct get                          |      3 ms |
| 'dynamic' set                       |     33 ms |
| 'dynamic' get                       |     17 ms |
| Reflection set                      |    174 ms |
| Reflection get                      |     98 ms |
| Fasterflect set                     |    200 ms |
| Fasterflect get                     |    196 ms |
| Fasterflect cached set              |     11 ms |
| Fasterflect cached get              |      7 ms |


### Static Field Access
| Initialization                      | 1 iterations |
| --- | --- |
| Init info                           |      0 ms |
| Init setter                         |      0 ms |
| Init getter                         |      0 ms |


| Tests                               | 2000000 iterations |
| --- | --- |
| Direct set                          |      3 ms |
| Direct get                          |      3 ms |
| Reflection set                      |    209 ms |
| Reflection get                      |    180 ms |
| Fasterflect set                     |    220 ms |
| Fasterflect get                     |    201 ms |
| Fasterflect cached set              |     14 ms |
| Fasterflect cached get              |     12 ms |


### Property Access
| Initialization                      | 1 iterations |
| --- | --- |
| Init info                           |      0 ms |
| Init setter                         |      2 ms |
| Init getter                         |      0 ms |


| Tests                               | 2000000 iterations |
| --- | --- |
| Direct set                          |      3 ms |
| Direct get                          |      3 ms |
| 'dynamic' set                       |     36 ms |
| 'dynamic' get                       |     33 ms |
| Reflection set                      |    385 ms |
| Reflection get                      |    271 ms |
| Fasterflect set                     |    197 ms |
| Fasterflect get                     |    196 ms |
| Fasterflect cached set              |     14 ms |
| Fasterflect cached get              |     13 ms |


### Static Property Access
| Initialization                      | 1 iterations |
| --- | --- |
| Init info                           |      0 ms |
| Init setter                         |      0 ms |
| Init getter                         |      0 ms |


| Tests                               | 2000000 iterations |
| --- | --- |
| Direct set                          |      3 ms |
| Direct get                          |      3 ms |
| Reflection set                      |    373 ms |
| Reflection get                      |    260 ms |
| Fasterflect set                     |    201 ms |
| Fasterflect get                     |    200 ms |
| Fasterflect cached set              |     12 ms |
| Fasterflect cached get              |     11 ms |


### Method Invocation
| Initialization                      | 1 iterations |
| --- | --- |
| Init no-arg info                    |      0 ms |
| Init arg info                       |      0 ms |
| Init no-arg invoker                 |      2 ms |
| Init arg invoker                    |      0 ms |


| Tests                               | 2000000 iterations |
| --- | --- |
| Direct invoke                       |      3 ms |
| Direct invoke (arg)                 |      3 ms |
| 'dynamic' invoke                    |     27 ms |
| 'dynamic' invoke (arg)              |     31 ms |
| Reflection invoke                   |    211 ms |
| Reflection invoke (arg)             |    366 ms |
| Fasterflect invoke                  |    199 ms |
| Fasterflect invoke (arg)            |    238 ms |
| Fasterflect cached invoke           |      7 ms |
| Fasterflect cached invoke (arg)     |     10 ms |


### Static Method Invocation
| Initialization                      | 1 iterations |
| --- | --- |
| Init no-arg info                    |      0 ms |
| Init arg info                       |      0 ms |
| Init no-arg invoker                 |      0 ms |
| Init arg invoker                    |      0 ms |


| Tests                               | 2000000 iterations |
| --- | --- |
| Direct invoke                       |      3 ms |
| Direct invoke (arg)                 |      2 ms |
| Reflection invoke                   |    191 ms |
| Reflection invoke (arg)             |    338 ms |
| Fasterflect invoke                  |    198 ms |
| Fasterflect invoke (arg)            |    240 ms |
| Fasterflect cached invoke           |      7 ms |
| Fasterflect cached invoke (arg)     |      7 ms |


### Indexer Access
| Initialization                      | 1 iterations |
| --- | --- |
| Init setter info                    |      0 ms |
| Init getter info                    |      0 ms |
| Init setter                         |      0 ms |
| Init getter                         |      0 ms |


| Tests                               | 2000000 iterations |
| --- | --- |
| Direct set                          |      3 ms |
| Direct get                          |      3 ms |
| 'dynamic' set                       |     33 ms |
| 'dynamic' get                       |     32 ms |
| Reflection set                      |    603 ms |
| Reflection get                      |    491 ms |
| Fasterflect set                     |    346 ms |
| Fasterflect get                     |    297 ms |
| Fasterflect cached set              |     44 ms |
| Fasterflect cached get              |     44 ms |


### Array Element Access
| Initialization                      | 1 iterations |
| --- | --- |
| Init setter                         |      1 ms |
| Init getter                         |      0 ms |


| Tests                               | 2000000 iterations |
| --- | --- |
| Direct set                          |      3 ms |
| Direct get                          |      3 ms |
| Reflection set                      |     33 ms |
| Reflection get                      |     32 ms |
| Fasterflect set                     |     35 ms |
| Fasterflect get                     |     34 ms |
| Fasterflect cached set              |     14 ms |
| Fasterflect cached get              |     12 ms |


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


| Tests                               | 2000000 iterations |
| --- | --- |
| --- Static Method                   |      3 ms |
| Direct static invoke                |      3 ms |
| Direct static invoke (arg)          |      2 ms |
| Reflection static invoke            |    192 ms |
| Reflection static invoke (arg)      |    340 ms |
| Fasterflect static invoke           |    204 ms |
| Fasterflect static invoke (arg)     |    316 ms |


### Metadata Lookup
| Initialization                      | 1 iterations |
| --- | --- |
| Init Flags                          |      0 ms |


| Tests                               | 2000000 iterations |
| --- | --- |
| --- Fields                          |      3 ms |
| Reflection GetField                 |     76 ms |
| Fasterflect Field                   |     95 ms |
| Reflection GetFields                |    174 ms |
| Fasterflect Fields                  |    188 ms |
| Fasterflect Fields+1                |    315 ms |
| Fasterflect Fields+5                |    398 ms |
| --- Properties                      |      3 ms |
| Reflection GetProperty              |     97 ms |
| Fasterflect Property                |    105 ms |
| Reflection GetProperties            |    165 ms |
| Fasterflect Properties              |    180 ms |
| Fasterflect Properties+1            |    312 ms |
| Fasterflect Properties+5            |    407 ms |
| --- Members                         |      3 ms |
| Reflection GetMember                |    792 ms |
| Fasterflect Member                  |    830 ms |
| Reflection GetMembers               |   1305 ms |
| Fasterflect Members                 |   1485 ms |
| Fasterflect Members+1               |   2390 ms |
| Fasterflect Members+5               |   2934 ms |
| --- Methods                         |      3 ms |
| Reflection GetMethod                |    428 ms |
| Fasterflect Method                  |    455 ms |
| Reflection GetMethods               |    591 ms |
| Fasterflect Methods                 |    470 ms |
| Fasterflect Methods+1               |   1298 ms |
| Fasterflect Methods+2               |   1189 ms |
| Fasterflect Methods+1+1             |   1079 ms |
| Fasterflect Members M               |    677 ms |
| --- Constructors                    |      2 ms |
| Reflection GetConstructor           |    100 ms |
| Fasterflect Constructor             |    101 ms |
| Reflection GetConstructors          |    144 ms |
| Fasterflect Constructors            |    137 ms |


