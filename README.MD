# DEEP LEARNING REPOSITORY

## TEMPLATE EVERY PROJECT STRUCTURES FOLLOWS

```
├── 📁 builds
│   └── 📁 ver-[id]
│       ├── 📁 param
│       ├── ⚙️ build.json
│       └── [--others--]
├── 📁 params
│   ├── [--others--]
│   └── 📝 README.MD
├── 📁 train
|   ├── [--others--]
|   └── 📝 README.MD
└── 📝 INFO.MD
```


**builds** folder contain the json architecrue of the projects with param in **param** folder.
The **param** folder consist of uniform type of files such as `.npz`, `.pt` or even `.txt` files.

**params** folder contain all the whole architecture version, it's must be different from the **param** folder because the **param** can be used directly to compile process.


## ABOUT
This repository is my personal deep learning architecture that will be implemented in FPGA core with certain input and output followed by architecture and the ability of the hardware.
