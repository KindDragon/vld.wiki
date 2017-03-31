This section briefly describes the basics of using Visual Leak Detector (VLD).

**Important!** : Before using VLD with any Visual C{"++"} project, you must first add the Visual Leak Detector include and library directories to the Visual C{"++"} include and library directory search paths:
_For all compiler versions take care to ensure that no junk characters get added when you add the include and library paths. If you browse to the "Program Files(x86) folder using the dialog box provided by Visual Studio and select it you could end up seeing the "%" replacing the "(". _

**And remember to close and open the Visual Studio IDE once you have modified the default include and library paths which the compiler and linker would always look at.**

* **Visual C{"++"} 2010/2012/2013**: Go to _View ->Property Manager_, select _Microsoft.Cpp.Win32.user_. Select _VC{"++"} Directories_ and then _"Include files"_ from the tree. Add the _include_ subdirectory from the Visual Leak Detector installation directory. Move it to the bottom of the list. Then select _"Library files"_ from the drop-down menu and add the _lib\Win32_ subdirectory from the Visual Leak Detector installation directory. Again, move it to the bottom of the list. Repeat for _Microsoft.Cpp.x64.user_, but select _lib\Win64_ subdirectory instead.
* **Visual C{"++"} 2005 and 2008**: Go to _Tools -> Options -> Projects_ and _Solutions -> VC{"++"} Directories_. Select _"Include files"_ from the _"Show Directories For"_ drop-down menu. Add the _include_ subdirectory from the Visual Leak Detector installation directory. Move it to the bottom of the list. Then select _"Library files"_ from the drop-down menu and add the _lib\Win32_ subdirectory from the Visual Leak Detector installation directory. Again, move it to the bottom of the list. 
* **Visual C{"++"} 2003**: Go to _Project Properties -> C/C{"++"} -> General -> Additional Include Directories_ and add the include subdirectory from the Visual Leak Detector installation directory. Move it to the bottom of the list. Then select _Additional Library Directories_ and add the _lib\Win32_ subdirectory from the Visual Leak Detector installation directory. Again, move it to the bottom of the list. 


To use VLD with your project, follow these simple steps:

# In at least one C/C{"++"} source file from your program, include the _vld.h_ header file. It should not matter which file you add the include statement to. It also should not matter in what order the header is included in relation to other headers. The only exception is _stdafx.h_ (or any other precompiled header). A precompiled header, such as stdafx.h, must always be the first header included in a source file, so _vld.h_ must be included after any precompiled headers. 
# If your program contains one or more DLLs that you would also like to check for memory leaks, then also include _vld.h_ in at least one source file from each DLL to be included in leak detection. 
# Build the debug version of your program. 

: **Note**: Unlike earlier (pre-1.9) versions of VLD, it is now acceptable to include _vld.h_ in every source file, or to include it in a common header that is included by many or all source files. Only one copy of the VLD code will be loaded into the process, regardless of how many source files include _vld.h_.

VLD will detect memory leaks in your program whenever you run the debug version. When you run the program under the Visual C{"++"} debugger, a report of all the memory leaks detected will be displayed in the debugger's output window when your program exits (the report can optionally be saved to a file instead, see _ReportFile_ under _Configuration Options_). Double-clicking on a source file's line number in the memory leak report will take you to that file and line in the editor window, allowing easy navigation of the code path leading up to the allocation that resulted in the memory leak.

: **Note**: When you build release versions of your program, VLD will not be linked into the executable. So it is safe to leave _vld.h_ included in your source files when doing release builds. Doing so will not result in any performance degradation or any other undesirable overhead.