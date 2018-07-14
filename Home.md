## Trouble Shooting

### Inconsistant Python Version
```vim
YouCompleteMe unavailable: dlopen(/usr/local/Cellar/python/2.7.13/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-d
ynload/_io.so, 2): Symbol not found: __PyCodecInfo_GetIncrementalDecoder
  Referenced from: /usr/local/Cellar/python/2.7.13/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_io.so
  Expected in: flat namespace
 in /usr/local/Cellar/python/2.7.13/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_io.so
```
```bash
py import sys; print(sys.version)
# 2.7.10 (v2.7.10:15c95b7d81dc, May 23 2015, 09:33:12)
# [GCC 4.2.1 (Apple Inc. build 5666) (dot 3)]
```
System python version is 2.7.10, but python installed with brew is 2.7.13, so YCM cannot find the correct .so file. After installing python of version 2.7.10, the problem was solved.