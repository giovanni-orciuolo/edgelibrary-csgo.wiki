MemoryManager static class handle the memory indeed. It declares and implement useful functions based on Windows WPM and RPM. There are also functions for Pattern Scanning to find dynamic offsets in memory on-fly.

Here there are explanations for every function present in MemoryManager

    HANDLE GetProcessHandle();

Returns the handle of the process currently attached to MemoryManager. (Return type: HANDLE)

    DWORD GetProcessID();

Returns the PID of the process currently attached to MemoryManager. (Return type: DWORD)

    template<class c>
    static c Read(DWORD dwAddress);

Returns the value that has been read in memory on the dwAddress. (Return type: ANY)

    template<class c>
    static c Read(DWORD dwAddress, c value);

Another version of the previous function, this assign directly by reference the value found. (Return type: ANY)

    template<class c>
    static bool Write(DWORD dwAddress, c value);

Writes in the area of memory at dwAddress a certain value, and returns true/false if the operation succeeded/failed. (Return type: bool)

    static bool AttachProcess(char* processName);

The program will try to attach to a certain process, and returns true/false if the operation succeeded/failed. (Return type: bool)

    static MODULEENTRY32 AttachModule(LPSTR moduleName);

The program will try to get the handle of the module entry of the parameter, and returns the whole struct. (Return type: MODULEENTRY32)

    static DWORD FindPattern(DWORD start, DWORD size, const char* sig, const char* mask);

Finds the pattern of a specific signature and a specific mask in the process, and returns it as DWORD. (Return type: DWORD)

    static DWORD FindPatternArr(DWORD start, DWORD size, const char* mask, int count, ...);

Finds the pattern array based on a mask and a not known amount of integers written in hex format. (Return type: DWORD)

