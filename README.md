## Installation

### Prerequisites
- Need to change the cuda paht in src/CMakeLists.txt.
  ```bash
   set(CMAKE_CUDA_COMPILER "/usr/local/cuda-12.2/bin/nvcc")
   set(CMAKE_CUDA_ARCHITECTURES 52 60 61 75 86 89)
  ```

### Build and Install
```bash
python setup.py install --headless --with-cuda --bullet
```
