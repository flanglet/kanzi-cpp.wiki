Kanzi 2.3.0

Ubuntu 24.04 LTS

Ubuntu clang version 18.1.3

Tests performed on a AWS c5a8xlarge: AMD EPYC 7R32 (32 vCPUs), 64 GB RAM 

using Lzbench 1.8 (https://github.com/inikep/lzbench)


## Text

```
Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  17991 MB/s 18283 MB/s   100000000 100.00 /home/ubuntu/data/enwik8
kanzi 2.3 -1              791 MB/s  3206 MB/s    43746013  43.75 /home/ubuntu/data/enwik8
kanzi 2.3 -2              754 MB/s  2292 MB/s    37816909  37.82 /home/ubuntu/data/enwik8
kanzi 2.3 -3              448 MB/s  1490 MB/s    33865379  33.87 /home/ubuntu/data/enwik8
kanzi 2.3 -4              414 MB/s  1102 MB/s    29597573  29.60 /home/ubuntu/data/enwik8
kanzi 2.3 -5              230 MB/s   432 MB/s    26528019  26.53 /home/ubuntu/data/enwik8
kanzi 2.3 -6              158 MB/s   263 MB/s    24076670  24.08 /home/ubuntu/data/enwik8
kanzi 2.3 -7             57.1 MB/s  77.4 MB/s    22817369  22.82 /home/ubuntu/data/enwik8
kanzi 2.3 -8             21.6 MB/s  21.6 MB/s    21181979  21.18 /home/ubuntu/data/enwik8
kanzi 2.3 -9             7.86 MB/s  7.59 MB/s    20035134  20.04 /home/ubuntu/data/enwik8
zstd 1.5.5 -1             290 MB/s  1044 MB/s    40667563  40.67 /home/ubuntu/data/enwik8
zstd 1.5.5 -3             167 MB/s   890 MB/s    35461800  35.46 /home/ubuntu/data/enwik8
zstd 1.5.5 -5            89.7 MB/s   845 MB/s    33702880  33.70 /home/ubuntu/data/enwik8
zstd 1.5.5 -7            53.4 MB/s   885 MB/s    31985564  31.99 /home/ubuntu/data/enwik8
zstd 1.5.5 -9            37.5 MB/s   906 MB/s    31082023  31.08 /home/ubuntu/data/enwik8
zstd 1.5.5 -11           18.5 MB/s   924 MB/s    30423538  30.42 /home/ubuntu/data/enwik8
zstd 1.5.5 -15           3.82 MB/s   942 MB/s    29436415  29.44 /home/ubuntu/data/enwik8
zstd 1.5.5 -19           1.78 MB/s   887 MB/s    26952099  26.95 /home/ubuntu/data/enwik8
brotli 1.0.9 -1           158 MB/s   286 MB/s    39123256  39.12 /home/ubuntu/data/enwik8
brotli 1.0.9 -5          28.4 MB/s   354 MB/s    31776971  31.78 /home/ubuntu/data/enwik8
brotli 1.0.9 -9          6.51 MB/s   382 MB/s    29468806  29.47 /home/ubuntu/data/enwik8
lzma 19.00 -3            14.9 MB/s  62.3 MB/s    32646159  32.65 /home/ubuntu/data/enwik8
lzma 19.00 -5            1.52 MB/s  83.6 MB/s    25894396  25.89 /home/ubuntu/data/enwik8
lzma 19.00 -9            1.21 MB/s  82.4 MB/s    24857728  24.86 /home/ubuntu/data/enwik8
```

## UTF

```
Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  17575 MB/s 17981 MB/s  1000000000 100.00 /tmp/zhwiki100.xml
kanzi 2.3 -1             1057 MB/s  3434 MB/s   429050243  42.91 /tmp/zhwiki100.xml
kanzi 2.3 -2             1022 MB/s  2648 MB/s   375981936  37.60 /tmp/zhwiki100.xml
kanzi 2.3 -3              624 MB/s  2507 MB/s   339959720  34.00 /tmp/zhwiki100.xml
kanzi 2.3 -4              663 MB/s  1722 MB/s   305571627  30.56 /tmp/zhwiki100.xml
kanzi 2.3 -5              249 MB/s   464 MB/s   294867019  29.49 /tmp/zhwiki100.xml
kanzi 2.3 -6              169 MB/s   296 MB/s   259381201  25.94 /tmp/zhwiki100.xml
kanzi 2.3 -7              108 MB/s   157 MB/s   241322940  24.13 /tmp/zhwiki100.xml
kanzi 2.3 -8             34.0 MB/s  33.4 MB/s   218743955  21.87 /tmp/zhwiki100.xml
kanzi 2.3 -9             18.5 MB/s  17.8 MB/s   206113715  20.61 /tmp/zhwiki100.xml
zstd 1.5.5 -1             340 MB/s   971 MB/s   445710343  44.57 /tmp/zhwiki100.xml
zstd 1.5.5 -3             195 MB/s   961 MB/s   366139492  36.61 /tmp/zhwiki100.xml
zstd 1.5.5 -5            96.0 MB/s   907 MB/s   338301379  33.83 /tmp/zhwiki100.xml
zstd 1.5.5 -7            64.0 MB/s   922 MB/s   322412540  32.24 /tmp/zhwiki100.xml
zstd 1.5.5 -9            46.4 MB/s   925 MB/s   312137809  31.21 /tmp/zhwiki100.xml
zstd 1.5.5 -11           25.6 MB/s   934 MB/s   307615341  30.76 /tmp/zhwiki100.xml
zstd 1.5.5 -15           6.58 MB/s   937 MB/s   300654469  30.07 /tmp/zhwiki100.xml
zstd 1.5.5 -19           2.18 MB/s   835 MB/s   268137186  26.81 /tmp/zhwiki100.xml
brotli 1.0.9 -1           178 MB/s   299 MB/s   404390949  40.44 /tmp/zhwiki100.xml
brotli 1.0.9 -5          29.5 MB/s   315 MB/s   307510253  30.75 /tmp/zhwiki100.xml
brotli 1.0.9 -9          6.90 MB/s   344 MB/s   289348813  28.93 /tmp/zhwiki100.xml
lzma 19.00 -3            17.9 MB/s  63.5 MB/s   314668449  31.47 /tmp/zhwiki100.xml
lzma 19.00 -5            2.10 MB/s  80.0 MB/s   254952256  25.50 /tmp/zhwiki100.xml


Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  18068 MB/s 18282 MB/s   528742400 100.00 /tmp/bible-corpus-1.2.1.tar
kanzi 2.3 -1             1288 MB/s  4147 MB/s   133508939  25.25 /tmp/bible-corpus-1.2.1.tar
kanzi 2.3 -2             1299 MB/s  3324 MB/s   114891068  21.73 /tmp/bible-corpus-1.2.1.tar
kanzi 2.3 -3              780 MB/s  1852 MB/s   106857384  20.21 /tmp/bible-corpus-1.2.1.tar
kanzi 2.3 -4              563 MB/s  1402 MB/s    95686473  18.10 /tmp/bible-corpus-1.2.1.tar
kanzi 2.3 -5              227 MB/s   492 MB/s    73801116  13.96 /tmp/bible-corpus-1.2.1.tar
kanzi 2.3 -6              185 MB/s   340 MB/s    68119743  12.88 /tmp/bible-corpus-1.2.1.tar
kanzi 2.3 -7              121 MB/s   197 MB/s    66342620  12.55 /tmp/bible-corpus-1.2.1.tar
kanzi 2.3 -8             43.9 MB/s  42.4 MB/s    66251848  12.53 /tmp/bible-corpus-1.2.1.tar
kanzi 2.3 -9             27.7 MB/s  25.9 MB/s    63386179  11.99 /tmp/bible-corpus-1.2.1.tar
zstd 1.5.5 -1             338 MB/s  1208 MB/s   126995871  24.02 /tmp/bible-corpus-1.2.1.tar
zstd 1.5.5 -3             271 MB/s  1134 MB/s   116376646  22.01 /tmp/bible-corpus-1.2.1.tar
zstd 1.5.5 -5             117 MB/s  1136 MB/s   109023472  20.62 /tmp/bible-corpus-1.2.1.tar
zstd 1.5.5 -7            67.7 MB/s  1267 MB/s   101285389  19.16 /tmp/bible-corpus-1.2.1.tar
zstd 1.5.5 -9            50.1 MB/s  1302 MB/s    99692584  18.85 /tmp/bible-corpus-1.2.1.tar
zstd 1.5.5 -11           25.9 MB/s  1352 MB/s    95503597  18.06 /tmp/bible-corpus-1.2.1.tar
zstd 1.5.5 -15           5.63 MB/s  1402 MB/s    90910178  17.19 /tmp/bible-corpus-1.2.1.tar
zstd 1.5.5 -19           2.17 MB/s  1355 MB/s    81539122  15.42 /tmp/bible-corpus-1.2.1.tar
brotli 1.0.9 -1           252 MB/s   422 MB/s   132132275  24.99 /tmp/bible-corpus-1.2.1.tar
brotli 1.0.9 -5          45.6 MB/s   585 MB/s   100770998  19.06 /tmp/bible-corpus-1.2.1.tar
brotli 1.0.9 -9          10.6 MB/s   648 MB/s    91927177  17.39 /tmp/bible-corpus-1.2.1.tar
lzma 19.00 -3            23.9 MB/s  97.2 MB/s   105331038  19.92 /tmp/bible-corpus-1.2.1.tar
lzma 19.00 -5            2.87 MB/s   128 MB/s    85444814  16.16 /tmp/bible-corpus-1.2.1.tar
```

## Multimedia

```
memcpy                  18608 MB/s 18186 MB/s    48098321 100.00 /tmp/sony24.ppm
kanzi 2.3 -1             1173 MB/s  2733 MB/s    45180781  93.93 /tmp/sony24.ppm
kanzi 2.3 -2              976 MB/s  1591 MB/s    42701321  88.78 /tmp/sony24.ppm
kanzi 2.3 -3              346 MB/s  1554 MB/s    27567842  57.32 /tmp/sony24.ppm
kanzi 2.3 -4              510 MB/s   849 MB/s    23633853  49.14 /tmp/sony24.ppm
kanzi 2.3 -5              172 MB/s   241 MB/s    29679660  61.71 /tmp/sony24.ppm
kanzi 2.3 -6             54.8 MB/s  72.8 MB/s    27294459  56.75 /tmp/sony24.ppm
kanzi 2.3 -7             20.4 MB/s  21.5 MB/s    23605356  49.08 /tmp/sony24.ppm
kanzi 2.3 -8             6.46 MB/s  6.14 MB/s    24543915  51.03 /tmp/sony24.ppm
kanzi 2.3 -9             1.99 MB/s  1.80 MB/s    23732341  49.34 /tmp/sony24.ppm
zstd 1.5.5 -1             776 MB/s  1096 MB/s    45993167  95.62 /tmp/sony24.ppm
zstd 1.5.5 -3             160 MB/s   877 MB/s    43029433  89.46 /tmp/sony24.ppm
zstd 1.5.5 -5            70.4 MB/s   787 MB/s    39692114  82.52 /tmp/sony24.ppm
zstd 1.5.5 -7            58.3 MB/s   761 MB/s    38803294  80.67 /tmp/sony24.ppm
zstd 1.5.5 -9            46.4 MB/s   730 MB/s    38103674  79.22 /tmp/sony24.ppm
zstd 1.5.5 -11           23.9 MB/s   707 MB/s    37519024  78.00 /tmp/sony24.ppm
zstd 1.5.5 -15           7.44 MB/s   706 MB/s    37477632  77.92 /tmp/sony24.ppm
zstd 1.5.5 -19           2.84 MB/s   444 MB/s    34662486  72.07 /tmp/sony24.ppm
brotli 1.0.9 -1           233 MB/s   218 MB/s    44890500  93.33 /tmp/sony24.ppm
brotli 1.0.9 -5          20.0 MB/s   180 MB/s    38896171  80.87 /tmp/sony24.ppm
brotli 1.0.9 -9          2.56 MB/s   138 MB/s    36326510  75.53 /tmp/sony24.ppm
lzma 19.00 -3            10.1 MB/s  28.6 MB/s    33115618  68.85 /tmp/sony24.ppm
lzma 19.00 -5            2.38 MB/s  28.6 MB/s    30653077  63.73 /tmp/sony24.ppm


Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  18158 MB/s 18213 MB/s    45646892 100.00 /tmp/Wonderwall.wav
kanzi 2.3 -1             2798 MB/s  2353 MB/s    45595527  99.89 /tmp/Wonderwall.wav
kanzi 2.3 -2             1860 MB/s  1612 MB/s    43988471  96.37 /tmp/Wonderwall.wav
kanzi 2.3 -3              843 MB/s  1410 MB/s    40644936  89.04 /tmp/Wonderwall.wav
kanzi 2.3 -4              668 MB/s   740 MB/s    38965023  85.36 /tmp/Wonderwall.wav
kanzi 2.3 -5             81.4 MB/s   142 MB/s    43402602  95.08 /tmp/Wonderwall.wav
kanzi 2.3 -6             24.0 MB/s  55.7 MB/s    42715590  93.58 /tmp/Wonderwall.wav
kanzi 2.3 -7             15.9 MB/s  14.9 MB/s    41884120  91.76 /tmp/Wonderwall.wav
kanzi 2.3 -8             5.63 MB/s  5.37 MB/s    39160129  85.79 /tmp/Wonderwall.wav
kanzi 2.3 -9             1.56 MB/s  1.41 MB/s    38296474  83.90 /tmp/Wonderwall.wav
zstd 1.5.5 -1            1069 MB/s  1450 MB/s    44192870  96.81 /tmp/Wonderwall.wav
zstd 1.5.5 -3             952 MB/s  1439 MB/s    44180822  96.79 /tmp/Wonderwall.wav
zstd 1.5.5 -5             784 MB/s  1439 MB/s    44175908  96.78 /tmp/Wonderwall.wav
zstd 1.5.5 -7             737 MB/s  1436 MB/s    44175743  96.78 /tmp/Wonderwall.wav
zstd 1.5.5 -9             615 MB/s  1439 MB/s    44175634  96.78 /tmp/Wonderwall.wav
zstd 1.5.5 -11            462 MB/s  1438 MB/s    44175350  96.78 /tmp/Wonderwall.wav
zstd 1.5.5 -15           48.5 MB/s  1430 MB/s    44164191  96.75 /tmp/Wonderwall.wav
zstd 1.5.5 -19           3.98 MB/s  1399 MB/s    44171915  96.77 /tmp/Wonderwall.wav
brotli 1.0.9 -1           311 MB/s   150 MB/s    43954215  96.29 /tmp/Wonderwall.wav
brotli 1.0.9 -5          77.5 MB/s   148 MB/s    43866594  96.10 /tmp/Wonderwall.wav
brotli 1.0.9 -9          28.4 MB/s   148 MB/s    43861815  96.09 /tmp/Wonderwall.wav
lzma 19.00 -3            8.99 MB/s  19.3 MB/s    43496381  95.29 /tmp/Wonderwall.wav
lzma 19.00 -5            2.78 MB/s  19.3 MB/s    43074122  94.36 /tmp/Wonderwall.wav


Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  17995 MB/s 18447 MB/s   732372836 100.00 /tmp/osiris_mosaic.pgm
kanzi 2.3 -1             1866 MB/s  4289 MB/s   258706403  35.32 /tmp/osiris_mosaic.pgm
kanzi 2.3 -2             1772 MB/s  3299 MB/s   209377105  28.59 /tmp/osiris_mosaic.pgm
kanzi 2.3 -3              788 MB/s  3249 MB/s   213819168  29.20 /tmp/osiris_mosaic.pgm
kanzi 2.3 -4              871 MB/s  2315 MB/s   184255940  25.16 /tmp/osiris_mosaic.pgm
kanzi 2.3 -5              219 MB/s   434 MB/s   138478220  18.91 /tmp/osiris_mosaic.pgm
kanzi 2.3 -6              148 MB/s   249 MB/s   132395516  18.08 /tmp/osiris_mosaic.pgm
kanzi 2.3 -7             96.4 MB/s   143 MB/s   128030800  17.48 /tmp/osiris_mosaic.pgm
kanzi 2.3 -8             43.0 MB/s  42.7 MB/s   133736679  18.26 /tmp/osiris_mosaic.pgm
kanzi 2.3 -9             22.5 MB/s  22.1 MB/s   130038303  17.76 /tmp/osiris_mosaic.pgm
zstd 1.5.5 -1             272 MB/s  1043 MB/s   218393632  29.82 /tmp/osiris_mosaic.pgm
zstd 1.5.5 -3             199 MB/s   909 MB/s   215774024  29.46 /tmp/osiris_mosaic.pgm
zstd 1.5.5 -5            99.4 MB/s   881 MB/s   210762007  28.78 /tmp/osiris_mosaic.pgm
zstd 1.5.5 -7            48.9 MB/s  1028 MB/s   200522386  27.38 /tmp/osiris_mosaic.pgm
zstd 1.5.5 -9            35.2 MB/s  1053 MB/s   199405858  27.23 /tmp/osiris_mosaic.pgm
zstd 1.5.5 -11           15.7 MB/s  1068 MB/s   191638089  26.17 /tmp/osiris_mosaic.pgm
zstd 1.5.5 -15           2.60 MB/s  1129 MB/s   180084304  24.59 /tmp/osiris_mosaic.pgm
zstd 1.5.5 -19           1.64 MB/s  1118 MB/s   168229941  22.97 /tmp/osiris_mosaic.pgm
brotli 1.0.9 -1           191 MB/s   274 MB/s   232586166  31.76 /tmp/osiris_mosaic.pgm
brotli 1.0.9 -5          28.7 MB/s   399 MB/s   200763225  27.41 /tmp/osiris_mosaic.pgm
brotli 1.0.9 -9          5.04 MB/s   458 MB/s   186784787  25.50 /tmp/osiris_mosaic.pgm
lzma 19.00 -3            15.0 MB/s  68.7 MB/s   207414405  28.32 /tmp/osiris_mosaic.pgm
lzma 19.00 -5            1.20 MB/s   108 MB/s   165985971  22.66 /tmp/osiris_mosaic.pgm
```

## Mixed data

```
Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  17938 MB/s 18251 MB/s   871557120 100.00 /tmp/linux-5.1-rc5.tar
kanzi 2.3 -1             1348 MB/s  4300 MB/s   190951341  21.91 /tmp/linux-5.1-rc5.tar
kanzi 2.3 -2             1339 MB/s  3524 MB/s   165173740  18.95 /tmp/linux-5.1-rc5.tar
kanzi 2.3 -3              836 MB/s  2150 MB/s   151407998  17.37 /tmp/linux-5.1-rc5.tar
kanzi 2.3 -4              708 MB/s  1674 MB/s   133756333  15.35 /tmp/linux-5.1-rc5.tar
kanzi 2.3 -5              319 MB/s   566 MB/s   130791823  15.01 /tmp/linux-5.1-rc5.tar
kanzi 2.3 -6              174 MB/s   307 MB/s   112282048  12.88 /tmp/linux-5.1-rc5.tar
kanzi 2.3 -7              128 MB/s   182 MB/s   109392814  12.55 /tmp/linux-5.1-rc5.tar
kanzi 2.3 -8             47.4 MB/s  46.2 MB/s    84951578   9.75 /tmp/linux-5.1-rc5.tar
kanzi 2.3 -9             30.5 MB/s  29.4 MB/s    80538956   9.24 /tmp/linux-5.1-rc5.tar
zstd 1.5.5 -1             425 MB/s  1382 MB/s   176835714  20.29 /tmp/linux-5.1-rc5.tar
zstd 1.5.5 -3             300 MB/s  1317 MB/s   156969246  18.01 /tmp/linux-5.1-rc5.tar
zstd 1.5.5 -5             144 MB/s  1340 MB/s   143513737  16.47 /tmp/linux-5.1-rc5.tar
zstd 1.5.5 -7            86.8 MB/s  1455 MB/s   134434153  15.42 /tmp/linux-5.1-rc5.tar
zstd 1.5.5 -9            64.9 MB/s  1498 MB/s   130338868  14.95 /tmp/linux-5.1-rc5.tar
zstd 1.5.5 -11           35.0 MB/s  1524 MB/s   127698049  14.65 /tmp/linux-5.1-rc5.tar
zstd 1.5.5 -15           8.38 MB/s  1542 MB/s   124371555  14.27 /tmp/linux-5.1-rc5.tar
zstd 1.5.5 -19           2.56 MB/s  1418 MB/s   112467706  12.90 /tmp/linux-5.1-rc5.tar
brotli 1.0.9 -1           281 MB/s   475 MB/s   183443515  21.05 /tmp/linux-5.1-rc5.tar
brotli 1.0.9 -5          54.1 MB/s   613 MB/s   131730707  15.11 /tmp/linux-5.1-rc5.tar
brotli 1.0.9 -9          13.7 MB/s   653 MB/s   123010498  14.11 /tmp/linux-5.1-rc5.tar
lzma 19.00 -3            32.1 MB/s   119 MB/s   135830562  15.58 /tmp/linux-5.1-rc5.tar
lzma 19.00 -5            3.32 MB/s   148 MB/s   110770654  12.71 /tmp/linux-5.1-rc5.tar


Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  17847 MB/s 18004 MB/s   211957760 100.00 /home/ubuntu/data/silesia.tar
kanzi 2.3 -1             1066 MB/s  3830 MB/s    80277208  37.87 /home/ubuntu/data/silesia.tar
kanzi 2.3 -2             1083 MB/s  2450 MB/s    68195841  32.17 /home/ubuntu/data/silesia.tar
kanzi 2.3 -3              526 MB/s  1735 MB/s    65613691  30.96 /home/ubuntu/data/silesia.tar
kanzi 2.3 -4              413 MB/s  1011 MB/s    61249955  28.90 /home/ubuntu/data/silesia.tar
kanzi 2.3 -5              132 MB/s   271 MB/s    54039769  25.50 /home/ubuntu/data/silesia.tar
kanzi 2.3 -6             94.6 MB/s   199 MB/s    49567813  23.39 /home/ubuntu/data/silesia.tar
kanzi 2.3 -7             82.0 MB/s   113 MB/s    47520625  22.42 /home/ubuntu/data/silesia.tar
kanzi 2.3 -8             29.5 MB/s  29.3 MB/s    43167425  20.37 /home/ubuntu/data/silesia.tar
kanzi 2.3 -9             11.1 MB/s  10.7 MB/s    41497831  19.58 /home/ubuntu/data/silesia.tar
zstd 1.5.5 -1             386 MB/s  1167 MB/s    73432780  34.65 /home/ubuntu/data/silesia.tar
zstd 1.5.5 -3             231 MB/s  1058 MB/s    66522101  31.38 /home/ubuntu/data/silesia.tar
zstd 1.5.5 -5             114 MB/s  1039 MB/s    63043225  29.74 /home/ubuntu/data/silesia.tar
zstd 1.5.5 -7            71.5 MB/s  1107 MB/s    60552492  28.57 /home/ubuntu/data/silesia.tar
zstd 1.5.5 -9            53.0 MB/s  1128 MB/s    59381026  28.02 /home/ubuntu/data/silesia.tar
zstd 1.5.5 -11           28.0 MB/s  1155 MB/s    58265394  27.49 /home/ubuntu/data/silesia.tar
zstd 1.5.5 -15           6.94 MB/s  1188 MB/s    57171933  26.97 /home/ubuntu/data/silesia.tar
zstd 1.5.5 -19           2.49 MB/s  1015 MB/s    53000844  25.01 /home/ubuntu/data/silesia.tar
brotli 1.0.9 -1           222 MB/s   317 MB/s    73464866  34.66 /home/ubuntu/data/silesia.tar
brotli 1.0.9 -5          34.0 MB/s   396 MB/s    59633655  28.13 /home/ubuntu/data/silesia.tar
brotli 1.0.9 -9          7.92 MB/s   415 MB/s    56721497  26.76 /home/ubuntu/data/silesia.tar
lzma 19.00 -3            20.0 MB/s  70.4 MB/s    57807909  27.27 /home/ubuntu/data/silesia.tar
lzma 19.00 -5            2.88 MB/s  81.6 MB/s    49733544  23.46 /home/ubuntu/data/silesia.tar
lzma 19.00 -9            2.27 MB/s  82.9 MB/s    48692719  22.97 /home/ubuntu/data/silesia.tar
```

## DNA

```
Compressor name         Compress. Decompress. Compr. size  Ratio Filename
memcpy                  18018 MB/s 18140 MB/s   947966398 100.00 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.3 -1             1575 MB/s  4504 MB/s   166131168  17.53 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.3 -2             1549 MB/s  3714 MB/s   129065770  13.62 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.3 -3              983 MB/s  3781 MB/s   124749617  13.16 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.3 -4              706 MB/s  2328 MB/s   118485620  12.50 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.3 -5              207 MB/s   432 MB/s    98507919  10.39 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.3 -6              157 MB/s   312 MB/s    84251985   8.89 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.3 -7              106 MB/s   175 MB/s    77255480   8.15 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.3 -8             45.8 MB/s  44.5 MB/s   134027106  14.14 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
kanzi 2.3 -9             29.1 MB/s  28.2 MB/s   102310889  10.79 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.5 -1             350 MB/s  1076 MB/s   178713441  18.85 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.5 -3             340 MB/s  1146 MB/s   148805786  15.70 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.5 -5             129 MB/s  1022 MB/s   171153922  18.05 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.5 -7            71.6 MB/s  1247 MB/s   144940744  15.29 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.5 -9            54.5 MB/s  1312 MB/s   136475361  14.40 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.5 -11           29.8 MB/s  1528 MB/s   114000036  12.03 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
zstd 1.5.5 -15           3.71 MB/s  1814 MB/s    86138668   9.09 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
brotli 1.0.9 -1           256 MB/s   396 MB/s   237674326  25.07 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
brotli 1.0.9 -5          40.9 MB/s   608 MB/s   130066511  13.72 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
brotli 1.0.9 -9          8.48 MB/s   838 MB/s    92676624   9.78 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
lzma 19.00 -3            22.1 MB/s   103 MB/s   162313315  17.12 /tmp/SILVA_123_SSURef_Nr99_tax_silva.fasta
```