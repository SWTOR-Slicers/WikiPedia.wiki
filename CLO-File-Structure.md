1. [File Layout](#file-layout)
1. [File Header](#file-header)
1. [Data Header](#data-header)
1. [Bone Names](#bone-names)
1. [Top Bone Data](#top-bone-data)
1. [Bottom Bone Data](#bottom-bone-data)

Apparently, CLO files contain two set of bones. I'll call them "cloth" bones and "reference" bones respectively.

## File Layout <a name="file-layout"></a>

1. File Header
1. Data Header
1. Bone Names
1. Top Bone Data, array of (number of bones - 1) elements
1. Bottom Bone Data, array of (number of bones - 1) elements

## File Header <a name="file-header"></a>

Offset (h)|Type|Count|Description|Values
-|-|-|-|-
00|char|4|Signature|OLCB
04|uint32|1|Unknown count|1
08|uint32|1|Unknown count|10
0c|uint32|1|Data Size|Filesize - 16

## Data Header <a name="data-header"></a>

Offset (h)|Type|Count|Description|Values
-|-|-|-|-
00|uint32|1|Unknown|0
04|float|1|Unknown|-0.98, -2.5
08|float|3|Unknown|0.0
14|float|1|Unknown|N/A
18|float|4|Unknown|-1.0
28|uint32|1|Total number of bones|N/A
2c|uint32|1|Offset to bone names - 10h|70h
30|uint32|1|Number of "cloth" bones|N/A
34|uint32|1|Offset to top bone data - 10h|N/A
38|uint32|1|Number of "cloth" bones|N/A
3c|uint32|1|Offset to bottom bone data - 10h|N/A
40|uint32|3|Unknown|0
4c|uint32|1|Unknown|0, 2, 137
50|uint32|1|Unknown|0, 800, 13288
54|uint32|1|Unknown|0, 9
58|uint32|1|Unknown|0, 16576
5c|uint32|2|Unknown|0
64|uint32|1|Unknown|N/A
68|uint32|1|Unknown|N/A
6c|uint32|1|Unknown|0

## Bone Names <a name="bone-names"></a>

This section is 128-byte aligned. It contains an array of bone names (length equals number of bones), each name being 32-char long.

## Top Bone Data <a name="top-bone-data"></a>

Offset (h)|Type|Count|Description|Values
-|-|-|-|-
00|float|16|Rotations OR transformation matrix|N/A
40|float|4|Unknown|N/A
50|uint32|4|Unknown|N/A

## Bottom Bone Data <a name="bottom-bone-data"></a>

Offset (h)|Type|Count|Description|Values
-|-|-|-|-
00|float|4|Unknown|N/A
10|uint32|4|Unknown|N/A
20|uint32|1|Unknown|FFFFFFFFh