Kanzi 2.4.0

AMD Risen 9950X on Ubuntu 25.10

using Lzbench 2.2.1 @d1c833f (https://github.com/inikep/lzbench).

lzbench provide a means to run in memory benchmarks of compression and decompression.

This testing method should provide results closer to real life scenarios than blindly running all compressors either with 1 or 16 threads.  


## Text

```
Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
kanzi 2.5.0 -1         16  3143 MB/s 10407 MB/s   378012139  37.80 /tmp/enwik9
kanzi 2.5.0 -2         16  3691 MB/s 10235 MB/s   331049086  33.10 /tmp/enwik9
kanzi 2.5.0 -3         16  1908 MB/s  4557 MB/s   288501431  28.85 /tmp/enwik9
kanzi 2.5.0 -4         16  1252 MB/s  2158 MB/s   261397115  26.14 /tmp/enwik9
kanzi 2.5.0 -5         16   576 MB/s  1215 MB/s   232405274  23.24 /tmp/enwik9
kanzi 2.5.0 -6         16   375 MB/s   639 MB/s   209776674  20.98 /tmp/enwik9
kanzi 2.5.0 -7         16   239 MB/s   372 MB/s   198969239  19.90 /tmp/enwik9
kanzi 2.5.0 -8         16  64.2 MB/s  61.6 MB/s   183740649  18.37 /tmp/enwik9
kanzi 2.5.0 -9         16  42.0 MB/s  42.4 MB/s   173379107  17.34 /tmp/enwik9
zstd 1.5.7 -1          16  7642 MB/s  2615 MB/s   356916771  35.69 /tmp/enwik9
zstd 1.5.7 -6          16  1691 MB/s  2404 MB/s   286433463  28.64 /tmp/enwik9
zstd 1.5.7 -12         16   240 MB/s  2407 MB/s   266012607  26.60 /tmp/enwik9
zstd 1.5.7 -22         16  3.56 MB/s  1490 MB/s   213721210  21.37 /tmp/enwik9
brotli 1.2.0 -1         1   378 MB/s   630 MB/s   346792586  34.68 /tmp/enwik9
brotli 1.2.0 -3         1   182 MB/s   713 MB/s   323128300  32.31 /tmp/enwik9
brotli 1.2.0 -6         1  81.8 MB/s   825 MB/s   270757324  27.08 /tmp/enwik9
brotli 1.2.0 -9         1  22.3 MB/s   856 MB/s   257473585  25.75 /tmp/enwik9
lzav 5.7 -1             1   587 MB/s  3573 MB/s   393915280  39.39 /tmp/enwik9
lzav 5.7 -2             1   130 MB/s  3929 MB/s   330360210  33.04 /tmp/enwik9
libdeflate 1.24 -1      1   349 MB/s  1269 MB/s   349383354  34.94 /tmp/enwik9
libdeflate 1.24 -3      1   225 MB/s  1381 MB/s   336575385  33.66 /tmp/enwik9
libdeflate 1.24 -6      1   141 MB/s  1338 MB/s   323924787  32.39 /tmp/enwik9
lizard 2.1 -19          1  14.0 MB/s  3127 MB/s   372092974  37.21 /tmp/enwik9
lizard 2.1 -29          1  3.27 MB/s  2450 MB/s   323348239  32.33 /tmp/enwik9
lizard 2.1 -39          1  13.6 MB/s  2509 MB/s   334314019  33.43 /tmp/enwik9
lizard 2.1 -47          1  9.25 MB/s  1991 MB/s   307137980  30.71 /tmp/enwik9
zlib-ng 2.2.5 -1        1   336 MB/s   728 MB/s   468040773  46.80 /tmp/enwik9
zlib-ng 2.2.5 -4        1   143 MB/s   805 MB/s   332176751  33.22 /tmp/enwik9
zlib-ng 2.2.5 -9        1  51.7 MB/s   863 MB/s   323085840  32.31 /tmp/enwik9
xz 5.8.1 -1            16   393 MB/s   203 MB/s   292651596  29.27 /tmp/enwik9
xz 5.8.1 -5            16  36.6 MB/s   259 MB/s   236826792  23.68 /tmp/enwik9
xz 5.8.1 -9            16  8.44 MB/s   252 MB/s   215674156  21.57 /tmp/enwik9
bsc 3.3.11 -m0 -e2     16  87.9 MB/s   187 MB/s   164205780  16.42 /tmp/enwik9
bsc 3.3.11 -m0 -e1     16  92.0 MB/s   213 MB/s   165332714  16.53 /tmp/enwik9
bsc 3.3.11 -m0 -e0     16  94.6 MB/s   228 MB/s   167449680  16.74 /tmp/enwik9
```

## UTF

```
Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
kanzi 2.5.0 -1         16  2238 MB/s  7863 MB/s    43085373  43.09 /tmp/zhwiki100.xml
kanzi 2.5.0 -2         16  2756 MB/s  7618 MB/s    40192511  40.19 /tmp/zhwiki100.xml
kanzi 2.5.0 -3         16  1616 MB/s  4723 MB/s    34420543  34.42 /tmp/zhwiki100.xml
kanzi 2.5.0 -4         16  1006 MB/s  2119 MB/s    31845371  31.85 /tmp/zhwiki100.xml
kanzi 2.5.0 -5         16   356 MB/s   804 MB/s    30248313  30.25 /tmp/zhwiki100.xml
kanzi 2.5.0 -6         16   262 MB/s   459 MB/s    26668641  26.67 /tmp/zhwiki100.xml
kanzi 2.5.0 -7         16  83.4 MB/s   139 MB/s    24769788  24.77 /tmp/zhwiki100.xml
kanzi 2.5.0 -8         16  22.9 MB/s  21.8 MB/s    22619348  22.62 /tmp/zhwiki100.xml
kanzi 2.5.0 -9         16  7.78 MB/s  7.51 MB/s    21433548  21.43 /tmp/zhwiki100.xml
zstd 1.5.7 -1          16  7224 MB/s  2150 MB/s    46929277  46.93 /tmp/zhwiki100.xml
zstd 1.5.7 -6          16  1463 MB/s  2128 MB/s    34601879  34.60 /tmp/zhwiki100.xml
zstd 1.5.7 -12         16   154 MB/s  2081 MB/s    32189717  32.19 /tmp/zhwiki100.xml
zstd 1.5.7 -22         16  2.77 MB/s  1482 MB/s    26212594  26.21 /tmp/zhwiki100.xml
brotli 1.2.0 -1         1   360 MB/s   585 MB/s    42141701  42.14 /tmp/zhwiki100.xml
brotli 1.2.0 -3         1   179 MB/s   628 MB/s    39162194  39.16 /tmp/zhwiki100.xml
brotli 1.2.0 -6         1  80.4 MB/s   650 MB/s    31607429  31.61 /tmp/zhwiki100.xml
brotli 1.2.0 -9         1  19.6 MB/s   675 MB/s    30342895  30.34 /tmp/zhwiki100.xml
lzav 5.7 -1             1   608 MB/s  3319 MB/s    46367975  46.37 /tmp/zhwiki100.xml
lzav 5.7 -2             1   121 MB/s  3549 MB/s    39352590  39.35 /tmp/zhwiki100.xml
libdeflate 1.24 -1      1   297 MB/s  1114 MB/s    41584096  41.58 /tmp/zhwiki100.xml
libdeflate 1.24 -3      1   199 MB/s  1106 MB/s    39725763  39.73 /tmp/zhwiki100.xml
libdeflate 1.24 -6      1   141 MB/s  1105 MB/s    38677122  38.68 /tmp/zhwiki100.xml
lizard 2.1 -19          1  17.6 MB/s  3064 MB/s    43538402  43.54 /tmp/zhwiki100.xml
lizard 2.1 -29          1  4.04 MB/s  2517 MB/s    39889661  39.89 /tmp/zhwiki100.xml
lizard 2.1 -39          1  16.7 MB/s  2493 MB/s    40361169  40.36 /tmp/zhwiki100.xml
lizard 2.1 -47          1  8.86 MB/s  2046 MB/s    39100679  39.10 /tmp/zhwiki100.xml
zlib-ng 2.2.5 -1        1   302 MB/s   686 MB/s    52599763  52.60 /tmp/zhwiki100.xml
zlib-ng 2.2.5 -4        1   136 MB/s   708 MB/s    39958569  39.96 /tmp/zhwiki100.xml
zlib-ng 2.2.5 -9        1  62.5 MB/s   721 MB/s    38180311  38.18 /tmp/zhwiki100.xml
xz 5.8.1 -1            16   306 MB/s   179 MB/s    33649900  33.65 /tmp/zhwiki100.xml
xz 5.8.1 -5            16  15.1 MB/s   213 MB/s    27608580  27.61 /tmp/zhwiki100.xml
xz 5.8.1 -9            16  2.88 MB/s   210 MB/s    25512692  25.51 /tmp/zhwiki100.xml
bsc 3.3.11 -m0 -e2     16  88.9 MB/s   165 MB/s    22390526  22.39 /tmp/zhwiki100.xml
bsc 3.3.11 -m0 -e1     16  94.4 MB/s   202 MB/s    22536276  22.54 /tmp/zhwiki100.xml
bsc 3.3.11 -m0 -e0     16  98.4 MB/s   216 MB/s    22930714  22.93 /tmp/zhwiki100.xml
```

## Multimedia

```
Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
kanzi 2.5.0 -1         16  2041 MB/s  7691 MB/s    89433201  65.60 /tmp/polaroid.pnm
kanzi 2.5.0 -2         16  2617 MB/s  6308 MB/s    84059533  61.66 /tmp/polaroid.pnm
kanzi 2.5.0 -3         16  1264 MB/s  4791 MB/s    65904597  48.34 /tmp/polaroid.pnm
kanzi 2.5.0 -4         16   746 MB/s  1692 MB/s    57802365  42.40 /tmp/polaroid.pnm
kanzi 2.5.0 -5         16   392 MB/s   701 MB/s    51282184  37.62 /tmp/polaroid.pnm
kanzi 2.5.0 -6         16   302 MB/s   394 MB/s    47626556  34.94 /tmp/polaroid.pnm
kanzi 2.5.0 -7         16   102 MB/s   139 MB/s    43308731  31.77 /tmp/polaroid.pnm
kanzi 2.5.0 -8         16  23.6 MB/s  22.7 MB/s    43179539  31.67 /tmp/polaroid.pnm
kanzi 2.5.0 -9         16  8.81 MB/s  8.48 MB/s    41955392  30.78 /tmp/polaroid.pnm
zstd 1.5.7 -1          16  7013 MB/s  2025 MB/s   109854691  80.58 /tmp/polaroid.pnm
zstd 1.5.7 -6          16  1315 MB/s  1808 MB/s    73910589  54.22 /tmp/polaroid.pnm
zstd 1.5.7 -12         16   135 MB/s  1649 MB/s    69691050  51.12 /tmp/polaroid.pnm
zstd 1.5.7 -22         16  3.85 MB/s  1004 MB/s    59548934  43.68 /tmp/polaroid.pnm
brotli 1.2.0 -1         1   305 MB/s   448 MB/s    88903028  65.21 /tmp/polaroid.pnm
brotli 1.2.0 -3         1   157 MB/s   460 MB/s    85595395  62.79 /tmp/polaroid.pnm
brotli 1.2.0 -6         1  62.5 MB/s   464 MB/s    70097263  51.42 /tmp/polaroid.pnm
brotli 1.2.0 -9         1  11.6 MB/s   458 MB/s    66580913  48.84 /tmp/polaroid.pnm
lzav 5.7 -1             1   536 MB/s  3288 MB/s    98140477  71.99 /tmp/polaroid.pnm
lzav 5.7 -2             1  92.2 MB/s  3097 MB/s    83534303  61.28 /tmp/polaroid.pnm
libdeflate 1.24 -1      1   224 MB/s   807 MB/s    88570732  64.97 /tmp/polaroid.pnm
libdeflate 1.24 -3      1   146 MB/s   732 MB/s    80278938  58.89 /tmp/polaroid.pnm
libdeflate 1.24 -6      1   116 MB/s   716 MB/s    79661452  58.44 /tmp/polaroid.pnm
lizard 2.1 -19          1  28.2 MB/s  2648 MB/s    90491136  66.38 /tmp/polaroid.pnm
lizard 2.1 -29          1  5.81 MB/s  2317 MB/s    90662769  66.51 /tmp/polaroid.pnm
lizard 2.1 -39          1  26.8 MB/s  2154 MB/s    81898054  60.08 /tmp/polaroid.pnm 
lizard 2.1 -47          1  9.79 MB/s  1756 MB/s    82034381  60.18 /tmp/polaroid.pnm
zlib-ng 2.2.5 -1        1   221 MB/s   585 MB/s   107946469  79.18 /tmp/polaroid.pnm
zlib-ng 2.2.5 -4        1   111 MB/s   584 MB/s    87278781  64.02 /tmp/polaroid.pnm
zlib-ng 2.2.5 -9        1  55.4 MB/s   608 MB/s    76642031  56.22 /tmp/polaroid.pnm
xz 5.8.1 -1            16   203 MB/s   124 MB/s    65953996  48.38 /tmp/polaroid.pnm
xz 5.8.1 -5            16  15.0 MB/s   129 MB/s    55678884  40.84 /tmp/polaroid.pnm
xz 5.8.1 -9            16  3.44 MB/s   128 MB/s    54907448  40.28 /tmp/polaroid.pnm
bsc 3.3.11 -m0 -e2     16  84.7 MB/s   117 MB/s    43278982  31.75 /tmp/polaroid.pnm
bsc 3.3.11 -m0 -e1     16  91.3 MB/s   137 MB/s    43795272  32.13 /tmp/polaroid.pnm
bsc 3.3.11 -m0 -e0     16  99.3 MB/s   146 MB/s    45099848  33.08 /tmp/polaroid.pnm


Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
kanzi 2.5.0 -1         16  4219 MB/s  3506 MB/s    19549969  98.73 /tmp/Chopin.wav
kanzi 2.5.0 -2         16  2255 MB/s  2998 MB/s    16712799  84.41 /tmp/Chopin.wav
kanzi 2.5.0 -3         16   583 MB/s  2063 MB/s    13921683  70.31 /tmp/Chopin.wav
kanzi 2.5.0 -4         16   842 MB/s   968 MB/s    11970313  60.45 /tmp/Chopin.wav
kanzi 2.5.0 -5         16  93.4 MB/s   187 MB/s    15821216  79.90 /tmp/Chopin.wav
kanzi 2.5.0 -6         16  32.5 MB/s  52.6 MB/s    15270975  77.12 /tmp/Chopin.wav
kanzi 2.5.0 -7         16  14.0 MB/s  16.4 MB/s    14279062  72.11 /tmp/Chopin.wav
kanzi 2.5.0 -8         16  4.38 MB/s  3.95 MB/s    11567748  58.42 /tmp/Chopin.wav
kanzi 2.5.0 -9         16  2.27 MB/s  2.15 MB/s    10605986  53.56 /tmp/Chopin.wav
zstd 1.5.7 -1          16  8721 MB/s  2454 MB/s    16731455  84.50 /tmp/Chopin.wav
zstd 1.5.7 -6          16   687 MB/s  2264 MB/s    16685221  84.27 /tmp/Chopin.wav
zstd 1.5.7 -12         16  79.1 MB/s  1948 MB/s    16510127  83.38 /tmp/Chopin.wav
zstd 1.5.7 -22         16  8.06 MB/s  1618 MB/s    16677215  84.23 /tmp/Chopin.wav
brotli 1.2.0 -1         1   567 MB/s   370 MB/s    16742564  84.56 /tmp/Chopin.wav
brotli 1.2.0 -3         1   380 MB/s   369 MB/s    16702083  84.35 /tmp/Chopin.wav
brotli 1.2.0 -6         1   209 MB/s   371 MB/s    16640449  84.04 /tmp/Chopin.wav
brotli 1.2.0 -9         1  9.75 MB/s   368 MB/s    16576587  83.72 /tmp/Chopin.wav
lzav 5.7 -1             1 19477 MB/s 44028 MB/s    19601737  99.00 /tmp/Chopin.wav
lzav 5.7 -2             1   121 MB/s 20611 MB/s    19485052  98.41 /tmp/Chopin.wav
libdeflate 1.24 -1      1   219 MB/s   802 MB/s    16711054  84.40 /tmp/Chopin.wav
libdeflate 1.24 -3      1   147 MB/s   755 MB/s    16736521  84.53 /tmp/Chopin.wav
libdeflate 1.24 -6      1   136 MB/s   735 MB/s    16773880  84.71 /tmp/Chopin.wav
lizard 2.1 -19          1  68.0 MB/s 35203 MB/s    19475741  98.36 /tmp/Chopin.wav
lizard 2.1 -29          1  12.5 MB/s 35755 MB/s    19482071  98.39 /tmp/Chopin.wav
lizard 2.1 -39          1  66.9 MB/s  8454 MB/s    18735655  94.62 /tmp/Chopin.wav
lizard 2.1 -47          1  19.9 MB/s  9191 MB/s    19074499  96.33 /tmp/Chopin.wav
zlib-ng 2.2.5 -1        1   171 MB/s   644 MB/s    20696293 104.52 /tmp/Chopin.wav
zlib-ng 2.2.5 -4        1   101 MB/s   598 MB/s    16697091  84.33 /tmp/Chopin.wav
zlib-ng 2.2.5 -9        1  51.5 MB/s   502 MB/s    16849099  85.09 /tmp/Chopin.wav
xz 5.8.1 -1            16  53.3 MB/s  71.1 MB/s    15953440  80.57 /tmp/Chopin.wav
xz 5.8.1 -5            16  4.96 MB/s  74.1 MB/s    14435384  72.90 /tmp/Chopin.wav
xz 5.8.1 -9            16  5.30 MB/s  73.2 MB/s    14372020  72.58 /tmp/Chopin.wav
bsc 3.3.11 -m0 -e2     16  57.6 MB/s   100 MB/s    14722566  74.35 /tmp/Chopin.wav
bsc 3.3.11 -m0 -e1     16  63.8 MB/s   147 MB/s    14858176  75.04 /tmp/Chopin.wav
bsc 3.3.11 -m0 -e0     16  70.8 MB/s   173 MB/s    15040780  75.96 /tmp/Chopin.wav
```

## Mixed data

```
Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
kanzi 2.5.0 -1         16  5217 MB/s 12305 MB/s   232005856  20.34 /tmp/linux-5.15.180.tar
kanzi 2.5.0 -2         16  5606 MB/s 12169 MB/s   193120887  16.93 /tmp/linux-5.15.180.tar
kanzi 2.5.0 -3         16  2632 MB/s  5667 MB/s   171775295  15.06 /tmp/linux-5.15.180.tar
kanzi 2.5.0 -4         16  1671 MB/s  2805 MB/s   157970397  13.85 /tmp/linux-5.15.180.tar
kanzi 2.5.0 -5         16   668 MB/s  1297 MB/s   153893651  13.49 /tmp/linux-5.15.180.tar
kanzi 2.5.0 -6         16   370 MB/s   757 MB/s   131398785  11.52 /tmp/linux-5.15.180.tar
kanzi 2.5.0 -7         16   275 MB/s   470 MB/s   127293745  11.16 /tmp/linux-5.15.180.tar
kanzi 2.5.0 -8         16  93.0 MB/s  91.9 MB/s    98773050   8.66 /tmp/linux-5.15.180.tar
kanzi 2.5.0 -9         16  52.0 MB/s  51.4 MB/s    93452155   8.19 /tmp/linux-5.15.180.tar
zstd 1.5.7 -1          16 10068 MB/s  3321 MB/s   208218344  18.25 /tmp/linux-5.15.180.tar
zstd 1.5.7 -6          16  2693 MB/s  3279 MB/s   161697552  14.17 /tmp/linux-5.15.180.tar
zstd 1.5.7 -12         16   576 MB/s  3482 MB/s   150028771  13.15 /tmp/linux-5.15.180.tar
zstd 1.5.7 -22         16  5.56 MB/s  2628 MB/s   123959369  10.87 /tmp/linux-5.15.180.tar
brotli 1.2.0 -1         1   628 MB/s  1053 MB/s   221370882  19.40 /tmp/linux-5.15.180.tar
brotli 1.2.0 -3         1   314 MB/s  1265 MB/s   184491823  16.17 /tmp/linux-5.15.180.tar
brotli 1.2.0 -6         1   138 MB/s  1423 MB/s   150667528  13.21 /tmp/linux-5.15.180.tar
brotli 1.2.0 -9         1  41.7 MB/s  1474 MB/s   144172955  12.64 /tmp/linux-5.15.180.tar
lzav 5.7 -1             1   973 MB/s  5662 MB/s   248960798  21.82 /tmp/linux-5.15.180.tar
lzav 5.7 -2             1   235 MB/s  5885 MB/s   203542315  17.84 /tmp/linux-5.15.180.tar
libdeflate 1.24 -1      1   533 MB/s  2407 MB/s   226811615  19.88 /tmp/linux-5.15.180.tar
libdeflate 1.24 -3      1   372 MB/s  2607 MB/s   213012469  18.67 /tmp/linux-5.15.180.tar
libdeflate 1.24 -6      1   228 MB/s  2597 MB/s   198677866  17.42 /tmp/linux-5.15.180.tar
lizard 2.1 -19          1  7.13 MB/s  4084 MB/s   232900378  20.42 /tmp/linux-5.15.180.tar
lizard 2.1 -29          1  4.06 MB/s  3985 MB/s   182942618  16.04 /tmp/linux-5.15.180.tar
lizard 2.1 -39          1  6.94 MB/s  3330 MB/s   207334135  18.17 /tmp/linux-5.15.180.tar
lizard 2.1 -47          1  15.2 MB/s  3000 MB/s   176830917  15.50 /tmp/linux-5.15.180.tar
zlib-ng 2.2.5 -1        1   515 MB/s  1088 MB/s   307482898  26.95 /tmp/linux-5.15.180.tar
zlib-ng 2.2.5 -4        1   233 MB/s  1219 MB/s   208093586  18.24 /tmp/linux-5.15.180.tar
zlib-ng 2.2.5 -9        1  77.9 MB/s  1266 MB/s   196188695  17.20 /tmp/linux-5.15.180.tar
xz 5.8.1 -1            16   805 MB/s   370 MB/s   163751920  14.35 /tmp/linux-5.15.180.tar
xz 5.8.1 -5            16  91.8 MB/s   456 MB/s   132485824  11.61 /tmp/linux-5.15.180.tar
xz 5.8.1 -9            16  18.5 MB/s   475 MB/s   122500388  10.74 /tmp/linux-5.15.180.tar



Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
kanzi 2.4.0 -1         16  1427 MB/s  7250 MB/s    80245852  37.86 /tmp/silesia.tar
kanzi 2.4.0 -2         16  2828 MB/s  6205 MB/s    68860095  32.49 /tmp/silesia.tar
kanzi 2.4.0 -3         16  1124 MB/s  3554 MB/s    64266932  30.32 /tmp/silesia.tar
kanzi 2.4.0 -4         16   853 MB/s  1875 MB/s    61131550  28.84 /tmp/silesia.tar
kanzi 2.5.0 -1         16  2825 MB/s 10381 MB/s    79331047  37.43 /tmp/silesia.tar
kanzi 2.5.0 -2         16  3545 MB/s  9755 MB/s    68616617  32.37 /tmp/silesia.tar
kanzi 2.5.0 -3         16  1915 MB/s  5185 MB/s    63966790  30.18 /tmp/silesia.tar
kanzi 2.5.0 -4         16  1078 MB/s  2032 MB/s    61183753  28.87 /tmp/silesia.tar
kanzi 2.5.0 -5         16   391 MB/s   899 MB/s    53853698  25.41 /tmp/silesia.tar
kanzi 2.5.0 -6         16   222 MB/s   404 MB/s    49472080  23.34 /tmp/silesia.tar
kanzi 2.5.0 -7         16   164 MB/s   240 MB/s    47330418  22.33 /tmp/silesia.tar
kanzi 2.5.0 -8         16  44.9 MB/s  42.4 MB/s    42962909  20.27 /tmp/silesia.tar
kanzi 2.5.0 -9         16  17.3 MB/s  16.8 MB/s    41520666  19.59 /tmp/silesia.tar
zstd 1.5.7 -1          16  7968 MB/s  2628 MB/s    73295315  34.58 /tmp/silesia.tar
zstd 1.5.7 -3          16  3474 MB/s  2397 MB/s    66219029  31.24 /tmp/silesia.tar
zstd 1.5.7 -9          16   755 MB/s  2579 MB/s    59233477  27.95 /tmp/silesia.tar
brotli 1.2.0 -1         1   469 MB/s   649 MB/s    73441675  34.65 /tmp/silesia.tar
brotli 1.2.0 -3         1   226 MB/s   746 MB/s    67382591  31.79 /tmp/silesia.tar
brotli 1.2.0 -6         1  93.6 MB/s   822 MB/s    58486894  27.59 /tmp/silesia.tar
lzav 5.7 -1             1   871 MB/s  4952 MB/s    84635857  39.93 /tmp/silesia.tar
lzav 5.7 -2             1   166 MB/s  4902 MB/s    74453774  35.13 /tmp/silesia.tar
libdeflate 1.24 -1      1   385 MB/s  1468 MB/s    73502010  34.68 /tmp/silesia.tar
libdeflate 1.24 -3      1   259 MB/s  1510 MB/s    70171983  33.11 /tmp/silesia.tar
libdeflate 1.24 -6      1   166 MB/s  1523 MB/s    67511937  31.85 /tmp/silesia.tar
lizard 2.1 -19          1  9.51 MB/s  3847 MB/s    77415215  36.52 /tmp/silesia.tar
lizard 2.1 -29          1  4.33 MB/s  3317 MB/s    68698127  32.41 /tmp/silesia.tar
lizard 2.1 -39          1  9.13 MB/s  2942 MB/s    69810590  32.94 /tmp/silesia.tar
lizard 2.1 -47          1  11.6 MB/s  2390 MB/s    63701067  30.05 /tmp/silesia.tar
zlib-ng 2.2.5 -1        1   378 MB/s   859 MB/s    94128591  44.41 /tmp/silesia.tar
zlib-ng 2.2.5 -4        1   163 MB/s   914 MB/s    70320980  33.18 /tmp/silesia.tar
zlib-ng 2.2.5 -9        1  47.5 MB/s   941 MB/s    67587066  31.89 /tmp/silesia.tar
xz 5.8.1 -1            16   342 MB/s   199 MB/s    58767788  27.73 /tmp/silesia.tar
xz 5.8.1 -5            16  30.9 MB/s   228 MB/s    50262232  23.71 /tmp/silesia.tar
xz 5.8.1 -9            16  5.01 MB/s   230 MB/s    48802564  23.02 /tmp/silesia.tar
bsc 3.3.11 -m0 -e2     16  92.4 MB/s   171 MB/s    48751496  23.00 /tmp/silesia.tar
bsc 3.3.11 -m0 -e1     16  98.5 MB/s   204 MB/s    49302466  23.26 /tmp/silesia.tar
bsc 3.3.11 -m0 -e0     16   104 MB/s   225 MB/s    50272966  23.72 /tmp/silesia.tar
```

## DNA

```
Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
zxc 0.7.2 -5            1  51.7 MB/s  6426 MB/s   257489942  27.16 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.5.0 -1         16  5574 MB/s 11137 MB/s   318435198  33.59 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.5.0 -2         16  3981 MB/s  8271 MB/s   127353986  13.43 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.5.0 -3         16  3189 MB/s  8183 MB/s   118017064  12.45 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.5.0 -4         16  1451 MB/s  2804 MB/s   118485714  12.50 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.5.0 -5         16   386 MB/s   946 MB/s    98507418  10.39 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.5.0 -6         16   300 MB/s   702 MB/s    84251532   8.89 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.5.0 -7         16   184 MB/s   368 MB/s    77255347   8.15 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.5.0 -8         16  89.4 MB/s  86.7 MB/s    73786715   7.78 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.5.0 -9         16  59.1 MB/s  58.5 MB/s    66593605   7.02 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.7 -1          16  8470 MB/s  2365 MB/s   179326989  18.92 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.7 -6          16  2315 MB/s  2513 MB/s   158379209  16.71 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.7 -12         16   815 MB/s  3208 MB/s   114267916  12.05 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.7 -22         16  3.40 MB/s  3020 MB/s    47288082   4.99 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
brotli 1.2.0 -1         1   533 MB/s   826 MB/s   237674326  25.07 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
brotli 1.2.0 -3         1   223 MB/s   890 MB/s   206872216  21.82 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
brotli 1.2.0 -6         1  97.0 MB/s  1380 MB/s   119443702  12.60 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
lzav 5.7 -1             1   947 MB/s  5603 MB/s   275759824  29.09 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
lzav 5.7 -2             1   275 MB/s  5430 MB/s   217161466  22.91 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
libdeflate 1.24 -1      1   489 MB/s  1621 MB/s   295703098  31.19 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
libdeflate 1.24 -3      1   252 MB/s  2457 MB/s   239242976  25.24 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
libdeflate 1.24 -6      1   130 MB/s  2413 MB/s   205394912  21.67 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
lizard 2.1 -19          1  6.88 MB/s  3546 MB/s   194639562  20.53 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
bsc 3.3.11 -m0 -e2     16   108 MB/s   214 MB/s    43885668   4.63 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
bsc 3.3.11 -m0 -e1     16   109 MB/s   221 MB/s    44085878   4.65 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
bsc 3.3.11 -m0 -e0     16   108 MB/s   223 MB/s    45146256   4.76 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta

```