Kanzi 2.2

Tests performed on a AWS c5a8xlarge: AMD EPYC 7R32 (32 vCPUs), 64 GB RAM 

using Lzbench 1.8 (https://github.com/inikep/lzbench)


## Text

```
Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  18032 MB/s 18157 MB/s   100000000 100.00 /home/ubuntu/enwik8
kanzi 2.2 -1              750 MB/s  2917 MB/s    43747730  43.75 /home/ubuntu/enwik8
kanzi 2.2 -2              706 MB/s  2186 MB/s    37745093  37.75 /home/ubuntu/enwik8
kanzi 2.2 -3              435 MB/s  1427 MB/s    33839184  33.84 /home/ubuntu/enwik8
kanzi 2.2 -4              401 MB/s  1021 MB/s    29598635  29.60 /home/ubuntu/enwik8
kanzi 2.2 -5              226 MB/s   418 MB/s    26527955  26.53 /home/ubuntu/enwik8
kanzi 2.2 -6              157 MB/s   263 MB/s    24076669  24.08 /home/ubuntu/enwik8
kanzi 2.2 -7             55.4 MB/s  74.8 MB/s    22817364  22.82 /home/ubuntu/enwik8
kanzi 2.2 -8             21.2 MB/s  20.9 MB/s    21181978  21.18 /home/ubuntu/enwik8
kanzi 2.2 -9             7.75 MB/s  7.44 MB/s    20035133  20.04 /home/ubuntu/enwik8
zstd 1.5.5 -1             292 MB/s  1074 MB/s    40667563  40.67 /home/ubuntu/enwik8
zstd 1.5.5 -3             166 MB/s   934 MB/s    35461800  35.46 /home/ubuntu/enwik8
zstd 1.5.5 -5            88.4 MB/s   896 MB/s    33702880  33.70 /home/ubuntu/enwik8
zstd 1.5.5 -7            53.6 MB/s   942 MB/s    31985564  31.99 /home/ubuntu/enwik8
zstd 1.5.5 -9            37.7 MB/s   964 MB/s    31082023  31.08 /home/ubuntu/enwik8
zstd 1.5.5 -11           18.7 MB/s   983 MB/s    30423538  30.42 /home/ubuntu/enwik8
zstd 1.5.5 -15           3.88 MB/s   994 MB/s    29436415  29.44 /home/ubuntu/enwik8
zstd 1.5.5 -19           1.80 MB/s   955 MB/s    26952099  26.95 /home/ubuntu/enwik8
brotli 1.0.9 -1           160 MB/s   295 MB/s    39123256  39.12 /home/ubuntu/enwik8
brotli 1.0.9 -5          28.2 MB/s   367 MB/s    31776971  31.78 /home/ubuntu/enwik8
brotli 1.0.9 -9          6.61 MB/s   400 MB/s    29468806  29.47 /home/ubuntu/enwik8
lzma 19.00 -3            15.2 MB/s  64.5 MB/s    32646159  32.65 /home/ubuntu/enwik8
lzma 19.00 -5            1.57 MB/s  86.4 MB/s    25894396  25.89 /home/ubuntu/enwik8
lzma 19.00 -9            1.25 MB/s  85.7 MB/s    24857728  24.86 /home/ubuntu/enwik8
```

## UTF

```
Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  18188 MB/s 18257 MB/s   100000000 100.00 /tmp/zhwiki100.xml
kanzi 2.2 -1              708 MB/s  2780 MB/s    44764880  44.76 /tmp/zhwiki100.xml
kanzi 2.2 -2              663 MB/s  2095 MB/s    39172592  39.17 /tmp/zhwiki100.xml
kanzi 2.2 -3              567 MB/s  1943 MB/s    35454708  35.45 /tmp/zhwiki100.xml
kanzi 2.2 -4              508 MB/s  1247 MB/s    31843255  31.84 /tmp/zhwiki100.xml
kanzi 2.2 -5              197 MB/s   369 MB/s    30241273  30.24 /tmp/zhwiki100.xml
kanzi 2.2 -6              145 MB/s   241 MB/s    26668717  26.67 /tmp/zhwiki100.xml
kanzi 2.2 -7             44.7 MB/s  60.8 MB/s    24769800  24.77 /tmp/zhwiki100.xml
kanzi 2.2 -8             15.2 MB/s  14.6 MB/s    22619338  22.62 /tmp/zhwiki100.xml
kanzi 2.2 -9             4.73 MB/s  4.50 MB/s    21432805  21.43 /tmp/zhwiki100.xml
zstd 1.5.5 -1             328 MB/s   966 MB/s    46962776  46.96 /tmp/zhwiki100.xml
zstd 1.5.5 -3             184 MB/s   956 MB/s    38167630  38.17 /tmp/zhwiki100.xml
zstd 1.5.5 -5            90.7 MB/s   907 MB/s    35287368  35.29 /tmp/zhwiki100.xml
zstd 1.5.5 -7            60.4 MB/s   916 MB/s    33660167  33.66 /tmp/zhwiki100.xml
zstd 1.5.5 -11           23.5 MB/s   933 MB/s    32161583  32.16 /tmp/zhwiki100.xml
zstd 1.5.5 -15           6.22 MB/s   944 MB/s    31382075  31.38 /tmp/zhwiki100.xml
zstd 1.5.5 -19           2.21 MB/s   845 MB/s    28039644  28.04 /tmp/zhwiki100.xml
brotli 1.0.9 -1           172 MB/s   300 MB/s    42141701  42.14 /tmp/zhwiki100.xml
brotli 1.0.9 -5          28.3 MB/s   323 MB/s    32278433  32.28 /tmp/zhwiki100.xml
brotli 1.0.9 -9          6.76 MB/s   354 MB/s    30341839  30.34 /tmp/zhwiki100.xml
lzma 19.00 -3            16.7 MB/s  63.1 MB/s    33001562  33.00 /tmp/zhwiki100.xml
lzma 19.00 -5            2.09 MB/s  79.4 MB/s    26692689  26.69 /tmp/zhwiki100.xml
lzma 19.00 -9            1.59 MB/s  80.0 MB/s    25500140  25.50 /tmp/zhwiki100.xml


Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  18210 MB/s 17989 MB/s   528742400 100.00 /tmp/bible-corpus-1.2.1.tar
kanzi 2.2 -1             1239 MB/s  4202 MB/s   133757338  25.30 /tmp/bible-corpus-1.2.1.tar
kanzi 2.2 -2             1240 MB/s  3347 MB/s   115033405  21.76 /tmp/bible-corpus-1.2.1.tar
kanzi 2.2 -3              770 MB/s  1864 MB/s   106966520  20.23 /tmp/bible-corpus-1.2.1.tar
kanzi 2.2 -4              563 MB/s  1360 MB/s    95689844  18.10 /tmp/bible-corpus-1.2.1.tar
kanzi 2.2 -5              227 MB/s   490 MB/s    73801235  13.96 /tmp/bible-corpus-1.2.1.tar
kanzi 2.2 -6              184 MB/s   345 MB/s    68119742  12.88 /tmp/bible-corpus-1.2.1.tar
kanzi 2.2 -7              118 MB/s   189 MB/s    66342599  12.55 /tmp/bible-corpus-1.2.1.tar
kanzi 2.2 -8             42.8 MB/s  41.5 MB/s    66251847  12.53 /tmp/bible-corpus-1.2.1.tar
kanzi 2.2 -9             25.7 MB/s  25.8 MB/s    63386178  11.99 /tmp/bible-corpus-1.2.1.tar
zstd 1.5.5 -1             338 MB/s  1246 MB/s   126995871  24.02 /tmp/bible-corpus-1.2.1.tar
zstd 1.5.5 -3             264 MB/s  1181 MB/s   116376646  22.01 /tmp/bible-corpus-1.2.1.tar
zstd 1.5.5 -5             117 MB/s  1182 MB/s   109023472  20.62 /tmp/bible-corpus-1.2.1.tar
zstd 1.5.5 -7            68.4 MB/s  1317 MB/s   101285389  19.16 /tmp/bible-corpus-1.2.1.tar
zstd 1.5.5 -11           25.6 MB/s  1401 MB/s    95503597  18.06 /tmp/bible-corpus-1.2.1.tar
zstd 1.5.5 -15           5.87 MB/s  1451 MB/s    90910178  17.19 /tmp/bible-corpus-1.2.1.tar
brotli 1.0.9 -1           244 MB/s   444 MB/s   132132275  24.99 /tmp/bible-corpus-1.2.1.tar
brotli 1.0.9 -5          44.4 MB/s   614 MB/s   100770998  19.06 /tmp/bible-corpus-1.2.1.tar
brotli 1.0.9 -9          10.8 MB/s   678 MB/s    91927177  17.39 /tmp/bible-corpus-1.2.1.tar
lzma 19.00 -3            24.4 MB/s  99.3 MB/s   105331038  19.92 /tmp/bible-corpus-1.2.1.tar
lzma 19.00 -5            3.07 MB/s   131 MB/s    85444814  16.16 /tmp/bible-corpus-1.2.1.tar
```

## Multimedia

```
memcpy                  18236 MB/s 18666 MB/s    48098321 100.00 /tmp/sony24.ppm
kanzi 2.2 -1             1062 MB/s  2349 MB/s    45158479  93.89 /tmp/sony24.ppm
kanzi 2.2 -2              850 MB/s  1453 MB/s    42689171  88.75 /tmp/sony24.ppm
kanzi 2.2 -3              339 MB/s  1496 MB/s    27507875  57.19 /tmp/sony24.ppm
kanzi 2.2 -4              464 MB/s   732 MB/s    23667966  49.21 /tmp/sony24.ppm
kanzi 2.2 -5              168 MB/s   232 MB/s    29679641  61.71 /tmp/sony24.ppm
kanzi 2.2 -6             54.4 MB/s  73.0 MB/s    27294458  56.75 /tmp/sony24.ppm
kanzi 2.2 -7             19.4 MB/s  20.6 MB/s    23605347  49.08 /tmp/sony24.ppm
kanzi 2.2 -8             6.41 MB/s  6.07 MB/s    24543914  51.03 /tmp/sony24.ppm
kanzi 2.2 -9             1.96 MB/s  1.82 MB/s    23732340  49.34 /tmp/sony24.ppm
zstd 1.5.5 -1             783 MB/s  1105 MB/s    45993167  95.62 /tmp/sony24.ppm
zstd 1.5.5 -3             161 MB/s   886 MB/s    43029433  89.46 /tmp/sony24.ppm
zstd 1.5.5 -5            69.0 MB/s   802 MB/s    39692114  82.52 /tmp/sony24.ppm
zstd 1.5.5 -7            58.6 MB/s   781 MB/s    38803294  80.67 /tmp/sony24.ppm
zstd 1.5.5 -11           23.6 MB/s   726 MB/s    37519024  78.00 /tmp/sony24.ppm
zstd 1.5.5 -15           7.48 MB/s   727 MB/s    37477632  77.92 /tmp/sony24.ppm
zstd 1.5.5 -19           2.86 MB/s   465 MB/s    34662486  72.07 /tmp/sony24.ppm
brotli 1.0.9 -1           225 MB/s   223 MB/s    44890500  93.33 /tmp/sony24.ppm
brotli 1.0.9 -5          19.5 MB/s   184 MB/s    38896171  80.87 /tmp/sony24.ppm
brotli 1.0.9 -9          2.55 MB/s   141 MB/s    36326510  75.53 /tmp/sony24.ppm
lzma 19.00 -3            9.85 MB/s  29.1 MB/s    33115618  68.85 /tmp/sony24.ppm
lzma 19.00 -5            2.42 MB/s  29.0 MB/s    30653077  63.73 /tmp/sony24.ppm
lzma 19.00 -9            2.40 MB/s  29.1 MB/s    30643892  63.71 /tmp/sony24.ppm


Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  18355 MB/s 18348 MB/s    45646892 100.00 /tmp/Wonderwall.wav
kanzi 2.2 -1             2339 MB/s  1996 MB/s    45595534  99.89 /tmp/Wonderwall.wav
kanzi 2.2 -2             1655 MB/s  1463 MB/s    43988335  96.37 /tmp/Wonderwall.wav
kanzi 2.2 -3              877 MB/s  1358 MB/s    40644307  89.04 /tmp/Wonderwall.wav
kanzi 2.2 -4              623 MB/s   670 MB/s    38965616  85.36 /tmp/Wonderwall.wav
kanzi 2.2 -5             81.4 MB/s   141 MB/s    43402335  95.08 /tmp/Wonderwall.wav
kanzi 2.2 -6             24.2 MB/s  56.2 MB/s    42715589  93.58 /tmp/Wonderwall.wav
kanzi 2.2 -7             15.3 MB/s  14.7 MB/s    41884119  91.76 /tmp/Wonderwall.wav
kanzi 2.2 -8             5.77 MB/s  5.40 MB/s    39160128  85.79 /tmp/Wonderwall.wav
kanzi 2.2 -9             1.58 MB/s  1.45 MB/s    38296473  83.90 /tmp/Wonderwall.wav
zstd 1.5.5 -1            1071 MB/s  1452 MB/s    44192870  96.81 /tmp/Wonderwall.wav
zstd 1.5.5 -3             954 MB/s  1450 MB/s    44180822  96.79 /tmp/Wonderwall.wav
zstd 1.5.5 -5             777 MB/s  1448 MB/s    44175908  96.78 /tmp/Wonderwall.wav
zstd 1.5.5 -7             726 MB/s  1449 MB/s    44175743  96.78 /tmp/Wonderwall.wav
zstd 1.5.5 -11            479 MB/s  1452 MB/s    44175350  96.78 /tmp/Wonderwall.wav
zstd 1.5.5 -15           49.6 MB/s  1432 MB/s    44164191  96.75 /tmp/Wonderwall.wav
zstd 1.5.5 -19           3.98 MB/s  1403 MB/s    44171915  96.77 /tmp/Wonderwall.wav
brotli 1.0.9 -1           299 MB/s   153 MB/s    43954215  96.29 /tmp/Wonderwall.wav
brotli 1.0.9 -5          76.4 MB/s   150 MB/s    43866594  96.10 /tmp/Wonderwall.wav
brotli 1.0.9 -9          28.1 MB/s   150 MB/s    43861815  96.09 /tmp/Wonderwall.wav
lzma 19.00 -3            9.46 MB/s  19.5 MB/s    43496381  95.29 /tmp/Wonderwall.wav
lzma 19.00 -5            2.80 MB/s  19.5 MB/s    43074122  94.36 /tmp/Wonderwall.wav
lzma 19.00 -9            2.89 MB/s  19.5 MB/s    43070171  94.36 /tmp/Wonderwall.wav


Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  17808 MB/s 17448 MB/s   732372836 100.00 /tmp/osiris_mosaic.pgm
kanzi 2.2 -1             1675 MB/s  3954 MB/s   258986749  35.36 /tmp/osiris_mosaic.pgm
kanzi 2.2 -2             1676 MB/s  3159 MB/s   209125924  28.55 /tmp/osiris_mosaic.pgm
kanzi 2.2 -3              798 MB/s  3101 MB/s   213923996  29.21 /tmp/osiris_mosaic.pgm
kanzi 2.2 -4              843 MB/s  2117 MB/s   184268629  25.16 /tmp/osiris_mosaic.pgm
kanzi 2.2 -5              219 MB/s   438 MB/s   138478209  18.91 /tmp/osiris_mosaic.pgm
kanzi 2.2 -6              147 MB/s   250 MB/s   132395515  18.08 /tmp/osiris_mosaic.pgm
kanzi 2.2 -7             93.0 MB/s   136 MB/s   128030795  17.48 /tmp/osiris_mosaic.pgm
kanzi 2.2 -8             42.0 MB/s  41.6 MB/s   133736678  18.26 /tmp/osiris_mosaic.pgm
kanzi 2.2 -9             22.3 MB/s  22.1 MB/s   130038302  17.76 /tmp/osiris_mosaic.pgm
zstd 1.5.5 -1             274 MB/s  1078 MB/s   218393632  29.82 /tmp/osiris_mosaic.pgm
zstd 1.5.5 -3             195 MB/s   948 MB/s   215774024  29.46 /tmp/osiris_mosaic.pgm
zstd 1.5.5 -5            98.3 MB/s   915 MB/s   210762007  28.78 /tmp/osiris_mosaic.pgm
zstd 1.5.5 -7            50.2 MB/s  1068 MB/s   200522386  27.38 /tmp/osiris_mosaic.pgm
zstd 1.5.5 -11           16.3 MB/s  1117 MB/s   191638089  26.17 /tmp/osiris_mosaic.pgm
zstd 1.5.5 -15           2.67 MB/s  1177 MB/s   180084304  24.59 /tmp/osiris_mosaic.pgm
brotli 1.0.9 -1           195 MB/s   293 MB/s   232586166  31.76 /tmp/osiris_mosaic.pgm
brotli 1.0.9 -5          29.1 MB/s   438 MB/s   200763225  27.41 /tmp/osiris_mosaic.pgm
brotli 1.0.9 -9          5.03 MB/s   493 MB/s   186784787  25.50 /tmp/osiris_mosaic.pgm
lzma 19.00 -3            15.4 MB/s  71.0 MB/s   207414405  28.32 /tmp/osiris_mosaic.pgm
```

## Mixed data

```
Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  17857 MB/s 17205 MB/s   211957760 100.00 /home/ubuntu/silesia.tar
kanzi 2.2 -1             1042 MB/s  3180 MB/s    80284705  37.88 /home/ubuntu/silesia.tar
kanzi 2.2 -2              944 MB/s  2120 MB/s    68231498  32.19 /home/ubuntu/silesia.tar
kanzi 2.2 -3              529 MB/s  1533 MB/s    64916444  30.63 /home/ubuntu/silesia.tar
kanzi 2.2 -4              382 MB/s   989 MB/s    60770201  28.67 /home/ubuntu/silesia.tar
kanzi 2.2 -5              126 MB/s   268 MB/s    54051139  25.50 /home/ubuntu/silesia.tar
kanzi 2.2 -6             83.0 MB/s   180 MB/s    49517823  23.36 /home/ubuntu/silesia.tar
kanzi 2.2 -7             80.0 MB/s   100 MB/s    47308452  22.32 /home/ubuntu/silesia.tar
kanzi 2.2 -8             27.9 MB/s  26.7 MB/s    43247248  20.40 /home/ubuntu/silesia.tar
kanzi 2.2 -9             11.2 MB/s  11.0 MB/s    41807179  19.72 /home/ubuntu/silesia.tar
zstd 1.5.5 -1             389 MB/s  1190 MB/s    73422064  34.64 /home/ubuntu/silesia.tar
zstd 1.5.5 -3             232 MB/s  1089 MB/s    66524012  31.39 /home/ubuntu/silesia.tar
zstd 1.5.5 -5             113 MB/s  1073 MB/s    63040529  29.74 /home/ubuntu/silesia.tar
zstd 1.5.5 -7            71.9 MB/s  1143 MB/s    60546777  28.57 /home/ubuntu/silesia.tar
zstd 1.5.5 -11           28.0 MB/s  1193 MB/s    58262535  27.49 /home/ubuntu/silesia.tar
zstd 1.5.5 -15           7.11 MB/s  1221 MB/s    57169049  26.97 /home/ubuntu/silesia.tar
zstd 1.5.5 -19           2.52 MB/s  1047 MB/s    52990288  25.00 /home/ubuntu/silesia.tar
brotli 1.0.9 -1           222 MB/s   326 MB/s    73499460  34.68 /home/ubuntu/silesia.tar
brotli 1.0.9 -5          33.6 MB/s   406 MB/s    59567976  28.10 /home/ubuntu/silesia.tar
brotli 1.0.9 -9          8.08 MB/s   436 MB/s    56696856  26.75 /home/ubuntu/silesia.tar
lzma 19.00 -3            20.2 MB/s  71.6 MB/s    57808551  27.27 /home/ubuntu/silesia.tar
lzma 19.00 -5            3.02 MB/s  82.3 MB/s    49708525  23.45 /home/ubuntu/silesia.tar
lzma 19.00 -9            2.37 MB/s  83.4 MB/s    48709114  22.98 /home/ubuntu/silesia.tar


Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  17909 MB/s 18091 MB/s   871557120 100.00 /tmp/linux-5.1-rc5.tar
kanzi 2.2 -1             1307 MB/s  4164 MB/s   190985214  21.91 /tmp/linux-5.1-rc5.tar
kanzi 2.2 -2             1282 MB/s  3470 MB/s   165015079  18.93 /tmp/linux-5.1-rc5.tar
kanzi 2.2 -3              844 MB/s  2135 MB/s   151229301  17.35 /tmp/linux-5.1-rc5.tar
kanzi 2.2 -4              705 MB/s  1622 MB/s   133754451  15.35 /tmp/linux-5.1-rc5.tar
kanzi 2.2 -5              319 MB/s   561 MB/s   130791920  15.01 /tmp/linux-5.1-rc5.tar
kanzi 2.2 -6              175 MB/s   309 MB/s   112282047  12.88 /tmp/linux-5.1-rc5.tar
kanzi 2.2 -7              123 MB/s   175 MB/s   109392789  12.55 /tmp/linux-5.1-rc5.tar
kanzi 2.2 -8             46.2 MB/s  45.4 MB/s    84951577   9.75 /tmp/linux-5.1-rc5.tar
kanzi 2.2 -9             29.9 MB/s  29.3 MB/s    80538955   9.24 /tmp/linux-5.1-rc5.tar
zstd 1.5.5 -1             425 MB/s  1425 MB/s   176835714  20.29 /tmp/linux-5.1-rc5.tar
zstd 1.5.5 -3             303 MB/s  1374 MB/s   156969246  18.01 /tmp/linux-5.1-rc5.tar
zstd 1.5.5 -5             144 MB/s  1400 MB/s   143513737  16.47 /tmp/linux-5.1-rc5.tar
zstd 1.5.5 -7            88.8 MB/s  1520 MB/s   134434153  15.42 /tmp/linux-5.1-rc5.tar
zstd 1.5.5 -11           35.9 MB/s  1594 MB/s   127698049  14.65 /tmp/linux-5.1-rc5.tar
zstd 1.5.5 -15           8.71 MB/s  1614 MB/s   124371555  14.27 /tmp/linux-5.1-rc5.tar
brotli 1.0.9 -1           287 MB/s   505 MB/s   183443515  21.05 /tmp/linux-5.1-rc5.tar
brotli 1.0.9 -5          53.4 MB/s   645 MB/s   131730707  15.11 /tmp/linux-5.1-rc5.tar
brotli 1.0.9 -9          13.9 MB/s   687 MB/s   123010498  14.11 /tmp/linux-5.1-rc5.tar
lzma 19.00 -3            33.2 MB/s   122 MB/s   135830562  15.58 /tmp/linux-5.1-rc5.tar
lzma 19.00 -5            3.49 MB/s   152 MB/s   110770654  12.71 /tmp/linux-5.1-rc5.tar
```

## DNA

```
Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  17510 MB/s 18632 MB/s   945946624 100.00 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.2 -1             1531 MB/s  4482 MB/s   165812106  17.53 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.2 -2             1511 MB/s  3745 MB/s   128340821  13.57 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.2 -3              989 MB/s  3856 MB/s   124030902  13.11 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.2 -4              715 MB/s  2301 MB/s   118298757  12.51 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.2 -5              208 MB/s   443 MB/s    98352575  10.40 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.2 -6              163 MB/s   325 MB/s    84120836   8.89 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.2 -7              104 MB/s   168 MB/s    77255299   8.15 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.2 -8             44.8 MB/s  43.2 MB/s   133796889  14.14 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.2 -9             28.7 MB/s  28.1 MB/s   102133560  10.80 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.5 -1             349 MB/s  1105 MB/s   178411236  18.86 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.5 -3             335 MB/s  1189 MB/s   148545579  15.70 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.5 -5             128 MB/s  1055 MB/s   170865795  18.06 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.5 -7            71.9 MB/s  1286 MB/s   144695781  15.30 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.5 -11           30.3 MB/s  1581 MB/s   113808367  12.03 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.5 -15           3.77 MB/s  1883 MB/s    85987944   9.09 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
brotli 1.0.9 -1           258 MB/s   439 MB/s   237251180  25.08 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
brotli 1.0.9 -5          40.9 MB/s   642 MB/s   129850127  13.73 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
brotli 1.0.9 -9          8.59 MB/s   870 MB/s    92518219   9.78 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
lzma 19.00 -3            22.8 MB/s   104 MB/s   162042860  17.13 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
```