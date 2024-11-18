* Create Release Branch in Fork
* Update Documentation: run `.\build.ps1 --target=doc`
* Update Version: run `.\build.ps1 --target=release --nopublish --prerelease`
* Merge Release Branch
* Publish Release: run `.\build.ps1 --target=release`
* Create Release Notes