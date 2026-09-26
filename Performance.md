Kanzi 2.6.0

Ubuntu 26.04 LTS

lzbench 2.3.1 | Clang 21.1.8 | 64-bit Linux | AMD Ryzen 9 9950X 16-Core Processor            

lzbench provide a means to run in memory benchmarks of compression and decompression.

This testing method should provide results closer to real life scenarios than blindly running all compressors either with 1 or 16 threads.  


## Text

```
Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
kanzi 2.6.0 -1         16  3247 MB/s 10420 MB/s   378046017  37.80 /tmp/enwik9
kanzi 2.6.0 -2         16  3768 MB/s 10366 MB/s   331821958  33.18 /tmp/enwik9
kanzi 2.6.0 -3         16  1982 MB/s  4389 MB/s   288591050  28.86 /tmp/enwik9
kanzi 2.6.0 -4         16  1320 MB/s  2654 MB/s   260792579  26.08 /tmp/enwik9
kanzi 2.6.0 -5         16   587 MB/s  1098 MB/s   232343651  23.23 /tmp/enwik9
kanzi 2.6.0 -6         16   367 MB/s   649 MB/s   209776794  20.98 /tmp/enwik9
kanzi 2.6.0 -7         16   257 MB/s   360 MB/s   198969307  19.90 /tmp/enwik9
kanzi 2.6.0 -8         16  63.2 MB/s  60.0 MB/s   183740709  18.37 /tmp/enwik9
kanzi 2.6.0 -9         16  42.1 MB/s  41.0 MB/s   173379137  17.34 /tmp/enwik9
aceapex 1.0.1 -2       16   589 MB/s  3956 MB/s   328943528  32.89 /tmp/enwik9
zstd 1.5.7 -1          16  7225 MB/s  2533 MB/s   356916771  35.69 /tmp/enwik9
zstd 1.5.7 -3          16  4293 MB/s  2371 MB/s   312109705  31.21 /tmp/enwik9
zstd 1.5.7 -9          16   659 MB/s  2374 MB/s   272229657  27.22 /tmp/enwik9
zstd 1.5.7 -13         16   105 MB/s  2397 MB/s   263034316  26.30 /tmp/enwik9
lzav 5.16 -1            1   602 MB/s  3612 MB/s   393178193  39.32 /tmp/enwik9
lzav 5.16 -2            1   139 MB/s  3961 MB/s   326506895  32.65 /tmp/enwik9
bsc 3.3.12 -m0 -e2     16  87.3 MB/s   186 MB/s   164205780  16.42 /tmp/enwik9
bsc 3.3.12 -m0 -e1     16  91.5 MB/s   210 MB/s   165332714  16.53 /tmp/enwik9
bsc 3.3.12 -m0 -e0     16  93.1 MB/s   226 MB/s   167449680  16.74 /tmp/enwik9
libdeflate 1.25 -1      1   345 MB/s  1236 MB/s   349383354  34.94 /tmp/enwik9
libdeflate 1.25 -3      1   225 MB/s  1350 MB/s   336575385  33.66 /tmp/enwik9
libdeflate 1.25 -6      1   138 MB/s  1279 MB/s   323924787  32.39 /tmp/enwik9
xz 5.8.3 -1            16   385 MB/s   200 MB/s   292651596  29.27 /tmp/enwik9
xz 5.8.3 -5            16  36.1 MB/s   256 MB/s   236826792  23.68 /tmp/enwik9
xz 5.8.3 -9            16  8.39 MB/s   247 MB/s   215674156  21.57 /tmp/enwik9
brotli 1.2.0 -1         1   365 MB/s   608 MB/s   346792586  34.68 /tmp/enwik9
brotli 1.2.0 -3         1   183 MB/s   686 MB/s   323128300  32.31 /tmp/enwik9
brotli 1.2.0 -6         1  81.6 MB/s   795 MB/s   270757324  27.08 /tmp/enwik9
brotli 1.2.0 -9         1  22.2 MB/s   823 MB/s   257473585  25.75 /tmp/enwik9
zlib-ng 2.3.3 -1        1   333 MB/s   734 MB/s   468040773  46.80 /tmp/enwik9
zlib-ng 2.3.3 -4        1   141 MB/s   817 MB/s   332176751  33.22 /tmp/enwik9
zlib-ng 2.3.3 -9        1  51.6 MB/s   869 MB/s   323085840  32.31 /tmp/enwik9
zxc 0.14.1 -7           1  17.4 MB/s  5337 MB/s   327003104  32.70 /tmp/enwik9
```

## UTF

```
Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
kanzi 2.6.0 -1         16  2201 MB/s  9103 MB/s    43048337  43.05 /tmp/zhwiki100.xml
kanzi 2.6.0 -2         16  2707 MB/s  8183 MB/s    40171203  40.17 /tmp/zhwiki100.xml
kanzi 2.6.0 -3         16  1573 MB/s  5112 MB/s    34348815  34.35 /tmp/zhwiki100.xml
kanzi 2.6.0 -4         16   934 MB/s  2935 MB/s    31845395  31.85 /tmp/zhwiki100.xml
kanzi 2.6.0 -5         16   329 MB/s   753 MB/s    30248337  30.25 /tmp/zhwiki100.xml
kanzi 2.6.0 -6         16   260 MB/s   452 MB/s    26668653  26.67 /tmp/zhwiki100.xml
kanzi 2.6.0 -7         16  91.4 MB/s   138 MB/s    24769794  24.77 /tmp/zhwiki100.xml
kanzi 2.6.0 -8         16  23.0 MB/s  21.0 MB/s    22619354  22.62 /tmp/zhwiki100.xml
kanzi 2.6.0 -9         16  8.00 MB/s  7.34 MB/s    21433551  21.43 /tmp/zhwiki100.xml
aceapex 1.0.1 -2       16   550 MB/s  4757 MB/s    40114100  40.11 /tmp/zhwiki100.xml
zstd 1.5.7 -1          16  6910 MB/s  2078 MB/s    46929277  46.93 /tmp/zhwiki100.xml
zstd 1.5.7 -3          16  3239 MB/s  2035 MB/s    38110100  38.11 /tmp/zhwiki100.xml
zstd 1.5.7 -9          16   364 MB/s  2022 MB/s    32710989  32.71 /tmp/zhwiki100.xml
zstd 1.5.7 -13         16  65.8 MB/s  2014 MB/s    31869568  31.87 /tmp/zhwiki100.xml
lzav 5.16 -1            1   658 MB/s  3387 MB/s    46727848  46.73 /tmp/zhwiki100.xml
lzav 5.16 -2            1   134 MB/s  3543 MB/s    39017144  39.02 /tmp/zhwiki100.xml
bsc 3.3.12 -m0 -e2     16  87.5 MB/s   167 MB/s    22390526  22.39 /tmp/zhwiki100.xml
bsc 3.3.12 -m0 -e1     16  98.6 MB/s   204 MB/s    22536276  22.54 /tmp/zhwiki100.xml
bsc 3.3.12 -m0 -e0     16   103 MB/s   217 MB/s    22930714  22.93 /tmp/zhwiki100.xml
libdeflate 1.25 -1      1   290 MB/s  1086 MB/s    41584096  41.58 /tmp/zhwiki100.xml
libdeflate 1.25 -3      1   199 MB/s  1075 MB/s    39725763  39.73 /tmp/zhwiki100.xml
libdeflate 1.25 -6      1   137 MB/s  1073 MB/s    38677122  38.68 /tmp/zhwiki100.xml
xz 5.8.3 -1            16   301 MB/s   176 MB/s    33649900  33.65 /tmp/zhwiki100.xml
xz 5.8.3 -5            16  14.7 MB/s   209 MB/s    27608580  27.61 /tmp/zhwiki100.xml
xz 5.8.3 -9            16  2.81 MB/s   202 MB/s    25512692  25.51 /tmp/zhwiki100.xml
brotli 1.2.0 -1         1   352 MB/s   570 MB/s    42141701  42.14 /tmp/zhwiki100.xml
brotli 1.2.0 -3         1   177 MB/s   605 MB/s    39162194  39.16 /tmp/zhwiki100.xml
brotli 1.2.0 -6         1  78.9 MB/s   624 MB/s    31607429  31.61 /tmp/zhwiki100.xml
brotli 1.2.0 -9         1  18.6 MB/s   649 MB/s    30342895  30.34 /tmp/zhwiki100.xml
zlib-ng 2.3.3 -1        1   301 MB/s   696 MB/s    52599763  52.60 /tmp/zhwiki100.xml
zlib-ng 2.3.3 -4        1   133 MB/s   718 MB/s    39958569  39.96 /tmp/zhwiki100.xml
zlib-ng 2.3.3 -9        1  62.6 MB/s   733 MB/s    38180311  38.18 /tmp/zhwiki100.xml
zxc 0.14.1 -7           1  20.3 MB/s  4521 MB/s    40938888  40.94 /tmp/zhwiki100.xml
```

## Multimedia

```
Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
kanzi 2.6.0 -1         16  1952 MB/s  7195 MB/s    89770483  65.85 /tmp/polaroid.pnm
kanzi 2.6.0 -2         16  2722 MB/s  6680 MB/s    84073932  61.67 /tmp/polaroid.pnm
kanzi 2.6.0 -3         16  1417 MB/s  4965 MB/s    63897074  46.87 /tmp/polaroid.pnm
kanzi 2.6.0 -4         16   725 MB/s  2182 MB/s    55558288  40.75 /tmp/polaroid.pnm
kanzi 2.6.0 -5         16   385 MB/s   717 MB/s    51282217  37.62 /tmp/polaroid.pnm
kanzi 2.6.0 -6         16   297 MB/s   387 MB/s    47626573  34.94 /tmp/polaroid.pnm
kanzi 2.6.0 -7         16   115 MB/s   138 MB/s    43308740  31.77 /tmp/polaroid.pnm
kanzi 2.6.0 -8         16  23.3 MB/s  21.6 MB/s    43179548  31.67 /tmp/polaroid.pnm
kanzi 2.6.0 -9         16  8.91 MB/s  8.08 MB/s    41955397  30.78 /tmp/polaroid.pnm
aceapex 1.0.1 -2       16   340 MB/s  2353 MB/s    84595179  62.05 /tmp/polaroid.pnm
zstd 1.5.7 -1          16  6772 MB/s  1985 MB/s   109854691  80.58 /tmp/polaroid.pnm
zstd 1.5.7 -3          16  2813 MB/s  1493 MB/s    84141421  61.72 /tmp/polaroid.pnm
zstd 1.5.7 -9          16   372 MB/s  1608 MB/s    70969669  52.06 /tmp/polaroid.pnm
zstd 1.5.7 -13         16  56.8 MB/s  1606 MB/s    69465214  50.96 /tmp/polaroid.pnm
lzav 5.16 -1            1   575 MB/s  3281 MB/s    99446905  72.95 /tmp/polaroid.pnm
lzav 5.16 -2            1   109 MB/s  3145 MB/s    82913843  60.82 /tmp/polaroid.pnm
bsc 3.3.12 -m0 -e2     16  88.5 MB/s   115 MB/s    43278982  31.75 /tmp/polaroid.pnm
bsc 3.3.12 -m0 -e1     16  98.0 MB/s   136 MB/s    43795272  32.13 /tmp/polaroid.pnm
bsc 3.3.12 -m0 -e0     16   103 MB/s   146 MB/s    45099848  33.08 /tmp/polaroid.pnm
libdeflate 1.25 -1      1   218 MB/s   781 MB/s    88570732  64.97 /tmp/polaroid.pnm
libdeflate 1.25 -3      1   145 MB/s   709 MB/s    80278938  58.89 /tmp/polaroid.pnm
libdeflate 1.25 -6      1   111 MB/s   692 MB/s    79661452  58.44 /tmp/polaroid.pnm
xz 5.8.3 -1            16   197 MB/s   122 MB/s    65953996  48.38 /tmp/polaroid.pnm
xz 5.8.3 -5            16  14.9 MB/s   127 MB/s    55678884  40.84 /tmp/polaroid.pnm
xz 5.8.3 -9            16  3.36 MB/s   127 MB/s    54907448  40.28 /tmp/polaroid.pnm
brotli 1.2.0 -1         1   300 MB/s   435 MB/s    88903028  65.21 /tmp/polaroid.pnm
brotli 1.2.0 -3         1   156 MB/s   445 MB/s    85595395  62.79 /tmp/polaroid.pnm
brotli 1.2.0 -6         1  61.7 MB/s   445 MB/s    70097263  51.42 /tmp/polaroid.pnm
brotli 1.2.0 -9         1  11.2 MB/s   439 MB/s    66580913  48.84 /tmp/polaroid.pnm
zlib-ng 2.3.3 -1        1   224 MB/s   591 MB/s   107946469  79.18 /tmp/polaroid.pnm
zlib-ng 2.3.3 -4        1   110 MB/s   593 MB/s    87278781  64.02 /tmp/polaroid.pnm
zlib-ng 2.3.3 -9        1  55.1 MB/s   613 MB/s    76642031  56.22 /tmp/polaroid.pnm
zxc 0.14.1 -7           1  32.2 MB/s  3938 MB/s    86476338  63.43 /tmp/polaroid.pnm


Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
kanzi 2.6.0 -1         16  4099 MB/s  3573 MB/s    19549914  98.73 /tmp/Chopin.wav
kanzi 2.6.0 -2         16  2050 MB/s  2984 MB/s    16712826  84.41 /tmp/Chopin.wav
kanzi 2.6.0 -3         16  1109 MB/s  2187 MB/s    11661764  58.90 /tmp/Chopin.wav
kanzi 2.6.0 -4         16   449 MB/s  1176 MB/s     9860836  49.80 /tmp/Chopin.wav
kanzi 2.6.0 -5         16  92.9 MB/s   168 MB/s    15821221  79.90 /tmp/Chopin.wav
kanzi 2.6.0 -6         16  34.8 MB/s  52.4 MB/s    15270978  77.12 /tmp/Chopin.wav
kanzi 2.6.0 -7         16  15.2 MB/s  16.2 MB/s    14279064  72.11 /tmp/Chopin.wav
kanzi 2.6.0 -8         16  4.38 MB/s  3.79 MB/s    11567750  58.42 /tmp/Chopin.wav
kanzi 2.6.0 -9         16  2.36 MB/s  2.13 MB/s    10605987  53.56 /tmp/Chopin.wav
aceapex 1.0.1 -2       16   440 MB/s  5401 MB/s    16695712  84.32 /tmp/Chopin.wav
zstd 1.5.7 -1          16  8412 MB/s  2426 MB/s    16731455  84.50 /tmp/Chopin.wav
zstd 1.5.7 -3          16  2590 MB/s  2294 MB/s    16699732  84.34 /tmp/Chopin.wav
zstd 1.5.7 -9          16   254 MB/s  1978 MB/s    16601715  83.84 /tmp/Chopin.wav
zstd 1.5.7 -13         16  31.5 MB/s  1827 MB/s    16489102  83.28 /tmp/Chopin.wav
lzav 5.16 -1            1 23146 MB/s 43766 MB/s    19601739  99.00 /tmp/Chopin.wav
lzav 5.16 -2            1   249 MB/s 20722 MB/s    19482538  98.39 /tmp/Chopin.wav
bsc 3.3.12 -m0 -e2     16  57.0 MB/s  99.0 MB/s    14722566  74.35 /tmp/Chopin.wav
bsc 3.3.12 -m0 -e1     16  62.5 MB/s   162 MB/s    14858176  75.04 /tmp/Chopin.wav
bsc 3.3.12 -m0 -e0     16  66.3 MB/s   189 MB/s    15040780  75.96 /tmp/Chopin.wav
libdeflate 1.25 -1      1   215 MB/s   790 MB/s    16711054  84.40 /tmp/Chopin.wav
libdeflate 1.25 -3      1   146 MB/s   739 MB/s    16736521  84.53 /tmp/Chopin.wav
libdeflate 1.25 -6      1   128 MB/s   717 MB/s    16773880  84.71 /tmp/Chopin.wav
xz 5.8.3 -1            16  59.4 MB/s  70.0 MB/s    15953440  80.57 /tmp/Chopin.wav
xz 5.8.3 -5            16  4.71 MB/s  73.1 MB/s    14435384  72.90 /tmp/Chopin.wav
xz 5.8.3 -9            16  5.18 MB/s  72.2 MB/s    14372020  72.58 /tmp/Chopin.wav
brotli 1.2.0 -1         1   560 MB/s   370 MB/s    16742564  84.56 /tmp/Chopin.wav
brotli 1.2.0 -3         1   376 MB/s   367 MB/s    16702083  84.35 /tmp/Chopin.wav
brotli 1.2.0 -6         1   207 MB/s   369 MB/s    16640449  84.04 /tmp/Chopin.wav
brotli 1.2.0 -9         1  9.69 MB/s   365 MB/s    16576587  83.72 /tmp/Chopin.wav
zlib-ng 2.3.3 -1        1   174 MB/s   637 MB/s    20696293 104.52 /tmp/Chopin.wav
zlib-ng 2.3.3 -4        1   100 MB/s   591 MB/s    16697091  84.33 /tmp/Chopin.wav
zlib-ng 2.3.3 -9        1  52.2 MB/s   508 MB/s    16849099  85.09 /tmp/Chopin.wav
zxc 0.14.1 -7           1  45.1 MB/s  6143 MB/s    16913065  85.42 /tmp/Chopin.wav

```

## Mixed data

```
Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
kanzi 2.6.0 -1         16  5385 MB/s 11746 MB/s   228999160  20.07 /tmp/linux-5.15.180.tar
kanzi 2.6.0 -2         16  5692 MB/s 11790 MB/s   191947031  16.83 /tmp/linux-5.15.180.tar
kanzi 2.6.0 -3         16  2654 MB/s  5370 MB/s   170721672  14.96 /tmp/linux-5.15.180.tar
kanzi 2.6.0 -4         16  1719 MB/s  3606 MB/s   157839805  13.84 /tmp/linux-5.15.180.tar
kanzi 2.6.0 -5         16   667 MB/s  1181 MB/s   153880207  13.49 /tmp/linux-5.15.180.tar
kanzi 2.6.0 -6         16   365 MB/s   761 MB/s   131398921  11.52 /tmp/linux-5.15.180.tar
kanzi 2.6.0 -7         16   298 MB/s   462 MB/s   127293817  11.16 /tmp/linux-5.15.180.tar
kanzi 2.6.0 -8         16  93.7 MB/s  88.1 MB/s    98773118   8.66 /tmp/linux-5.15.180.tar
kanzi 2.6.0 -9         16  53.2 MB/s  50.9 MB/s    93452189   8.19 /tmp/linux-5.15.180.tar
aceapex 1.0.1 -2       16  1006 MB/s  6399 MB/s   191936441  16.82 /tmp/linux-5.15.180.tar
zstd 1.5.7 -1          16  9622 MB/s  3219 MB/s   208218344  18.25 /tmp/linux-5.15.180.tar
zstd 1.5.7 -3          16  6480 MB/s  3104 MB/s   184367243  16.16 /tmp/linux-5.15.180.tar
zstd 1.5.7 -9          16  1326 MB/s  3304 MB/s   153301030  13.44 /tmp/linux-5.15.180.tar
zstd 1.5.7 -13         16   261 MB/s  3331 MB/s   149209198  13.08 /tmp/linux-5.15.180.tar
lzav 5.16 -1            1  1049 MB/s  5589 MB/s   244625759  21.44 /tmp/linux-5.15.180.tar
lzav 5.16 -2            1   251 MB/s  5804 MB/s   201188966  17.64 /tmp/linux-5.15.180.tar
bsc 3.3.12 -m0 -e2     16   113 MB/s   273 MB/s   121493556  10.65 /tmp/linux-5.15.180.tar
bsc 3.3.12 -m0 -e1     16   118 MB/s   312 MB/s   122571756  10.74 /tmp/linux-5.15.180.tar
bsc 3.3.12 -m0 -e0     16   119 MB/s   325 MB/s   124773930  10.94 /tmp/linux-5.15.180.tar
libdeflate 1.25 -1      1   523 MB/s  2320 MB/s   226811615  19.88 /tmp/linux-5.15.180.tar
libdeflate 1.25 -3      1   372 MB/s  2473 MB/s   213012469  18.67 /tmp/linux-5.15.180.tar
libdeflate 1.25 -6      1   222 MB/s  2527 MB/s   198677866  17.42 /tmp/linux-5.15.180.tar
xz 5.8.3 -1            16   773 MB/s   365 MB/s   163751920  14.35 /tmp/linux-5.15.180.tar
xz 5.8.3 -5            16  89.7 MB/s   452 MB/s   132485824  11.61 /tmp/linux-5.15.180.tar
xz 5.8.3 -9            16  18.6 MB/s   475 MB/s   122500388  10.74 /tmp/linux-5.15.180.tar
brotli 1.2.0 -1         1   621 MB/s  1014 MB/s   221370882  19.40 /tmp/linux-5.15.180.tar
brotli 1.2.0 -3         1   312 MB/s  1220 MB/s   184491823  16.17 /tmp/linux-5.15.180.tar
brotli 1.2.0 -6         1   135 MB/s  1370 MB/s   150667528  13.21 /tmp/linux-5.15.180.tar
brotli 1.2.0 -9         1  43.9 MB/s  1413 MB/s   144172955  12.64 /tmp/linux-5.15.180.tar
zlib-ng 2.3.3 -1        1   514 MB/s  1093 MB/s   307482898  26.95 /tmp/linux-5.15.180.tar
zlib-ng 2.3.3 -4        1   228 MB/s  1244 MB/s   208093586  18.24 /tmp/linux-5.15.180.tar
zlib-ng 2.3.3 -9        1  75.0 MB/s  1293 MB/s   196188695  17.20 /tmp/linux-5.15.180.tar
zxc 0.14.1 -7            1  11.3 MB/s  6000 MB/s   207769250  18.21 /tmp/linux-5.15.180.tar



Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
kanzi 2.6.0 -1         16  2924 MB/s  9833 MB/s    79184953  37.36 /tmp/silesia.tar
kanzi 2.6.0 -2         16  3607 MB/s  9464 MB/s    68627317  32.38 /tmp/silesia.tar
kanzi 2.6.0 -3         16  1964 MB/s  5087 MB/s    63093405  29.77 /tmp/silesia.tar
kanzi 2.6.0 -4         16  1168 MB/s  2646 MB/s    60518853  28.55 /tmp/silesia.tar
kanzi 2.6.0 -5         16   365 MB/s   788 MB/s    53863201  25.41 /tmp/silesia.tar
kanzi 2.6.0 -6         16   230 MB/s   399 MB/s    49472106  23.34 /tmp/silesia.tar
kanzi 2.6.0 -7         16   176 MB/s   232 MB/s    47330427  22.33 /tmp/silesia.tar
kanzi 2.6.0 -8         16  44.7 MB/s  41.3 MB/s    43015390  20.29 /tmp/silesia.tar
kanzi 2.6.0 -9         16  17.3 MB/s  16.0 MB/s    41531305  19.59 /tmp/silesia.tar
aceapex 1.0.1 -2       16   496 MB/s  4527 MB/s    68201513  32.18 /tmp/silesia.tar
zstd 1.5.7 -1          16  7712 MB/s  2571 MB/s    73295315  34.58 /tmp/silesia.tar
zstd 1.5.7 -3          16  3247 MB/s  2337 MB/s    66219029  31.24 /tmp/silesia.tar
zstd 1.5.7 -9          16   758 MB/s  2519 MB/s    59233477  27.95 /tmp/silesia.tar
zstd 1.5.7 -13         16   118 MB/s  2571 MB/s    57843279  27.29 /tmp/silesia.tar
lzav 5.16 -1            1   884 MB/s  4979 MB/s    84584252  39.91 /tmp/silesia.tar
lzav 5.16 -2            1   192 MB/s  4825 MB/s    73877711  34.85 /tmp/silesia.tar
bsc 3.3.12 -m0 -e2     16  95.2 MB/s   165 MB/s    48751496  23.00 /tmp/silesia.tar
bsc 3.3.12 -m0 -e1     16   104 MB/s   203 MB/s    49302466  23.26 /tmp/silesia.tar
bsc 3.3.12 -m0 -e0     16   107 MB/s   221 MB/s    50272966  23.72 /tmp/silesia.tar
libdeflate 1.25 -1      1   376 MB/s  1403 MB/s    73502010  34.68 /tmp/silesia.tar
libdeflate 1.25 -3      1   257 MB/s  1467 MB/s    70171983  33.11 /tmp/silesia.tar
libdeflate 1.25 -6      1   160 MB/s  1484 MB/s    67511937  31.85 /tmp/silesia.tar
xz 5.8.3 -1            16   335 MB/s   196 MB/s    58767788  27.73 /tmp/silesia.tar
xz 5.8.3 -5            16  30.8 MB/s   225 MB/s    50262232  23.71 /tmp/silesia.tar
xz 5.8.3 -9            16  4.83 MB/s   225 MB/s    48802564  23.02 /tmp/silesia.tar
brotli 1.2.0 -1         1   449 MB/s   635 MB/s    73441675  34.65 /tmp/silesia.tar
brotli 1.2.0 -3         1   223 MB/s   725 MB/s    67382591  31.79 /tmp/silesia.tar
brotli 1.2.0 -6         1  91.8 MB/s   794 MB/s    58486894  27.59 /tmp/silesia.tar
brotli 1.2.0 -9         1  22.6 MB/s   805 MB/s    56695375  26.75 /tmp/silesia.tar
zlib-ng 2.3.3 -1        1   378 MB/s   867 MB/s    94128591  44.41 /tmp/silesia.tar
zlib-ng 2.3.3 -4        1   162 MB/s   919 MB/s    70320980  33.18 /tmp/silesia.tar
zlib-ng 2.3.3 -9        1  47.3 MB/s   948 MB/s    67587066  31.89 /tmp/silesia.tar
zxc 0.14.1 -7           1  11.9 MB/s  5254 MB/s    70154087  33.10 /tmp/silesia.tar
```

## DNA

```
Compressor name I_Threads Compress. Decompress. Compr. size  Ratio Filename
kanzi 2.6.0 -1         16  5465 MB/s 11787 MB/s   313628117  33.08 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.6.0 -2         16  4138 MB/s  8659 MB/s   126579428  13.35 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.6.0 -3         16  3338 MB/s  8648 MB/s   117168103  12.36 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.6.0 -4         16  1566 MB/s  3981 MB/s   118485941  12.50 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.6.0 -5         16   416 MB/s   963 MB/s    98507645  10.39 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.6.0 -6         16   305 MB/s   694 MB/s    84210802   8.88 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.6.0 -7         16   201 MB/s   369 MB/s    77255248   8.15 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.6.0 -8         16  91.7 MB/s  83.5 MB/s    73786772   7.78 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.6.0 -9         16  60.5 MB/s  58.0 MB/s    66593634   7.02 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
aceapex 1.0.1 -2       16   840 MB/s  4677 MB/s   192932511  20.35 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.7 -1          16  7986 MB/s  2233 MB/s   179326989  18.92 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.7 -3          16  6346 MB/s  2369 MB/s   149626806  15.78 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.7 -9          16  1470 MB/s  2687 MB/s   136818121  14.43 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.7 -13         16   222 MB/s  3058 MB/s   112592509  11.88 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
lzav 5.16 -1            1   947 MB/s  5557 MB/s   270139238  28.50 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
lzav 5.16 -2            1   318 MB/s  5275 MB/s   211825322  22.35 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
bsc 3.3.12 -m0 -e2     16   107 MB/s   214 MB/s    43885668   4.63 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
bsc 3.3.12 -m0 -e1     16   109 MB/s   222 MB/s    44085878   4.65 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
bsc 3.3.12 -m0 -e0     16   110 MB/s   226 MB/s    45146256   4.76 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
libdeflate 1.25 -1      1   483 MB/s  1579 MB/s   295703098  31.19 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
libdeflate 1.25 -3      1   252 MB/s  2408 MB/s   239242976  25.24 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
libdeflate 1.25 -6      1   126 MB/s  2334 MB/s   205394912  21.67 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
xz 5.8.3 -1            16   636 MB/s   232 MB/s   180841472  19.08 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
xz 5.8.3 -5            16  55.1 MB/s   576 MB/s    72468544   7.64 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
xz 5.8.3 -9            16  13.2 MB/s   656 MB/s    54961548   5.80 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
brotli 1.2.0 -1         1   510 MB/s   801 MB/s   237674326  25.07 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
brotli 1.2.0 -3         1   221 MB/s   854 MB/s   206872216  21.82 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
brotli 1.2.0 -6         1  96.3 MB/s  1308 MB/s   119443702  12.60 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
brotli 1.2.0 -9         1  37.6 MB/s  1596 MB/s    92689598   9.78 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zlib-ng 2.3.3 -1        1   499 MB/s  1002 MB/s   491131113  51.81 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zlib-ng 2.3.3 -4        1   159 MB/s  1263 MB/s   221184286  23.33 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zlib-ng 2.3.3 -9        1  7.24 MB/s  1156 MB/s   177056580  18.68 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zxc 0.14.1 -7           1  4.85 MB/s  5617 MB/s   165706637  17.48 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
```