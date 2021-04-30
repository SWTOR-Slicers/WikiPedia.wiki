## File Layout

1. File Header
2. Bone Names
3. Bone Data, array of (number of bones - 1) elements
4. Footer

## File Header

Offset (h)|Type|Count|Description|Values
-|-|-|-|-
00|char|4|Signature|OLCB
04|uint32|1|Unknown count|1
08|uint32|1|Unknown count|10
0c|uint32|1|Data Size|Filesize - 16
10|uint32|1|Unknown|0
14|float|1|Unknown|-0.98, -2.5
18|float|3|Unknown|0.0
24|float|1|Unknown|N/A
28|float|4|Unknown|-1.0
38|uint32|1|Number of bones|N/A
3c|uint32|1|Unknown|70
40|uint32|1|Unknown count|N/A
44|uint32|1|Unknown|N/A
48|uint32|1|Unknown count (same as 40h)|N/A
4c|uint32|1|Unknown|N/A
50|uint32|3|Unknown|0
5c|uint32|1|Unknown|0, 2, 137
60|uint32|1|Unknown|0, 800, 13288
64|uint32|1|Unknown|0, 9
68|uint32|1|Unknown|0, 16576
6c|uint32|2|Unknown|0
74|uint32|1|Unknown|N/A
78|uint32|1|Unknown|N/A
7c|uint32|1|Unknown|0

## Bone Names

This section is 128-byte aligned. It contains an array of bone names (length equals number of bones), each name being 32-char long.

## Bone Data

Offset (h)|Type|Count|Description|Values
-|-|-|-|-
00|float|16|Rotations OR transformation matrix|N/A
N/A|float|4|Unknown|N/A
N/A|uint32|4|Unknown|N/A

## Footer

Offset (h)|Type|Count|Description|Values
-|-|-|-|-
00|float|4|Unknown|N/A
10|uint32|4|Unknown|N/A
24|uint32|1|Unknown|FFFFFFFFh
28|float|2|Unknown|N/A
30|uint32|1|Unknown|N/A
34|float|1|Unknown|N/A
38|uint32|5|Unknown|N/A
4c|float|2|Unknown|N/A