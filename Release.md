* Create Release Branch in Fork
* Update Version: run `.\build.ps1 --target=release --nopublish --prerelease`
* Update Documentation: run `.\build.ps1 --target=doc`
* Merge Release Branch
* Publish Release: run `.\build.ps1 --target=release`
* Create Release Notes