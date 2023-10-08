# `cpp-y2`
A small batch of second-year C++ exercises. The most recognizable pieces are `minixCat.cpp` and `minixLs.cpp`, which are low-level recreations of classic Unix commands using Minix filesystem structures. `start.cpp` contains the shared structs/constants and feels more like a sandbox or starting point than a polished program.  
This is very much "systems class" code : structs for inodes, directory entries, zones, manual offsets, and enough Linux/Minix flavor to make you remember that filesystems are not magic, just bytes wearing a trench coat.  
Compile files individually depending on what you want to test :
```bash
g++ minixCat.cpp -o minixCat
g++ minixLs.cpp -o minixLs
```
Expect these programs to make more sense with the original TP subject or a compatible filesystem image nearby. Also remember that I had no idea what we were doing at this point as we had barely any explanations in class :(
