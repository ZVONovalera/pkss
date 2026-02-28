all: hello.exe

hello.exe: hello.cpp main.cpp
    cl /EHsc hello.cpp main.cpp /Fe:hello.exe

run: hello.exe
    hello.exe

clean:
    -del /Q hello.exe *.obj 2>nul
