### Response

| Timestamp | Name | Point | Emblem | Memo |
|-----------|------|-------|--------|------|
|           |      |       |        |      |
|           |      |       |        |      |
|           |      |       |        |      |

### Constant

| Name             | Value   |
|------------------|---------|
| Start Time       |         |
| End Time         |         |
|                  |         |
| Name on response |         |
| SheetA           | PlayerA |
| SheetB           | PlayerB |
| SheetC           | PlayerC |
| SheetD           | PlayerD |
|                  |         |
| Display Name     |         |
|                  | A       |
|                  | B       |
|                  | C       |
|                  | D       |

### Sheet (PlayerA)

| Timestamp                                                               | Point | Emblem | Max Point |   |   |   |   | Memo |
|-----------|-------|--------|-----------|---|---|---|---|------|
| =query('Response'!$A2:$F,"select A, C, D where B ='"&Constant!$B$6&"'") |       |        |           |   |   |   |   | =query('Response'!$A2:$F,"select E, F where B ='"&Constant!$B$6&"'") |