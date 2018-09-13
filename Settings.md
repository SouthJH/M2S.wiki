## Development Settings
* Windows 10
* NVIDIA graphic driver
* Cuda 9.2 toolkit  
> https://developer.nvidia.com/cuda-downloads  

* Visual Studio 2017

## Visual Studio Project Settings
1. C/C++  
    1. 일반  
        * 추가 포함 디렉터리  
        (your path)\NVIDIA GPU Computing Toolkit\CUDA\v9.2\include
1.  링커  
    1.  일반  
        * 추가 라이브러리 디렉터리  
        (your path)\NVIDIA GPU Computing Toolkit\CUDA\v9.2\lib\Win32 or  
        (your path)\NVIDIA GPU Computing Toolkit\CUDA\v9.2\lib\x64
    1.  입력  
        * 추가 종속성
        OpenCL.lib
