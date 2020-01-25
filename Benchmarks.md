Note: These are mostly experimental and anectodal. They have no significant meaning

## Multiprocessing.Pool (and ThreadPool)

Decompiling 62 TXT files to TOML:

| Trials | No process pool | Pool(cores=2) | Pool(cores=4) | ThreadPool(threads=4) |
|:------:|----------------:|--------------:|--------------:|----------------------:|
| 1 | 7.779s | 5.812s | 5.428s | 7.766s |
| 2 | 8.384s | 6.000s | 5.075s | 8.269s |
| 3 | 7.954s | 6.200s | 5.441s | 7.947s |

Looks like threads ([`multiprocessing.dummy.Pool`](https://docs.python.org/3/library/multiprocessing.html#module-multiprocessing.dummy)) provides zero benefit.

Compiling 62 TOML files to TXT:

| Trials | No process pool | Pool(cores=2) | Pool(cores=4) |
|:------:|----------------:|--------------:|--------------:|
| 1 | 18.559s | 12.487s | 9.835s |
| 2 | 18.190s | 12.162s | 9.749s |
| 3 | 17.288s | 12.201s | 9.311s |
