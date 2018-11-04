## Windows Visual Studio
1. _'*.dll' 을(를) 로드했습니다. PDB 파일을 찾거나 열 수 없습니다._  
> 디버그 > 옵션 > 디버깅 > 기호 > 기호 파일(.pdb) 위치(s) > Microsoft 기호 서버 체크

## M2S
1. _clBuildProgram Error (CL_BUILD_PROGRAM_FAILURE): source file is not valid UTF-8_
> To your kernel source code for clCreateProgramWithSource parameter  
open your kernel.cl file with fopen(file_name, "rb"), not fopen(file_name, "r")

2. _OpenCL is not available: 갑자기 OpenCL이 동작하지 않을 때_
>Graphic Driver, CUDA toolkit 재설치 후 재부팅 해도 해결 안 됨  
모니터 출력을 CPU 내장 그래픽카드로 바꾼 후 재부팅 후 다시 동작  
(이렇게 하니 CUDA가 동작을 안 함. 이유 불분명)