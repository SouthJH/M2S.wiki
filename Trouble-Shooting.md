## Windows Visual Studio
1. _'*.dll' 을(를) 로드했습니다. PDB 파일을 찾거나 열 수 없습니다._  
> 디버그 > 옵션 > 디버깅 > 기호 > 기호 파일(.pdb) 위치(s) > Microsoft 기호 서버 체크

## M2S
1. _clBuildProgram Error (CL_BUILD_PROGRAM_FAILURE): source file is not valid UTF-8_
> To your kernel source code for clCreateProgramWithSource parameter  
open your kernel.cl file with fopen(file_name, "rb"), not fopen(file_name, "r")