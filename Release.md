* Create Release Branch in Fork [ng1x/release-1x.x.x(-XX.X)]
* Update Documentation: run `.\build.ps1 --target=doc`
* Update Version: run `.\build.ps1 --target=release --nopublish --prerelease`
* Merge Release Branch
* Publish Release: run `.\build.ps1 --target=release`
* Create Release Notes