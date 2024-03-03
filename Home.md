# Welcome to SyMFONION!
Welcome to the symfonion wiki!
Please visit [Installing SyMFONION](https://github.com/dakusui/symfonion#installing-symfonion) first!

```

                        +--------+        +-------+   body+----------------+1     n+----------+
                        | Groove |        |Pattern|<>-+-->|Stroke          |<>---->|  Note    |
                        +--------+        +-------+1  |  n+----------------+       +----------+
                             A                A       |   |volume:int[]    |       |int key   |
                             |1               |1      |   |pan:int[]       |       |int accent|
                             |                |       |   |reverb:int[]    |       +----------+
                             |                |       |   |chorus:int[]    |
                             |                |       |   |pitch:int[]     |
                             |                |       |   |modulation:int[]|
                             |                |       |   |program:int     |
                             |                |       |   |tempo:int       |
                             |                |       |   +----------------+
                             |                |       |defaultParameters
                             |                |       |   +----------+
                             |                |       +-->|Parameters|
                             |                |          1+----------+
                             |                |
                        +----+---+        +---+---+
                        | Groove |        |Pattern|
                        +--------+        +-------+
                             A                A
                             |1               |1
                             |                |
                             |                |
                             |1               |1
    +--------+          +---------+        +-----+
    |Sequence|<>------->|Paragraph|------->|Part |
    +--------+  1     * +---------+ 1   *  +-----+
                                              |1
                                              |
                                              |
                                              |1
                                              V
                                          +--------+
                                          |Channel |
                                          +--------+
                                          |number  |
                                          +--------+
                                              |
                                              |
                                              V
                                         +----------+
                                         |MidiDevice|                                              
                                         +----------+

```

## Pages
* [[Command line manual]]
* [[Syntax]]
* [[Notes]]