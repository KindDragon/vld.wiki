For VS2013 use v120 as toolset
* Run `.\change_toolset.ps1 v120`
* Change toolset for `vld` and `libformat` to `Visual Studio 2013 (v120)`
* Change `VldToolset` to `v120` in `src\tests\Common.props`
* Reopen solution and rebuild