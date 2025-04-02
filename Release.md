* Create Release Branch in Fork [ng1x/release-1x.x.x(-XX.X)]
* Update Documentation: run `.\build.ps1 --target=doc`
* Commit with subject 'doc: Update Documentation'
* Update Version: run `.\build.ps1 --target=release --nopublish --prerelease`
* Commit with subject 'chore: Change Version for next Release'
* Merge Release Branch
* Publish Release: run `.\build.ps1 --target=release`
* Create Release Notes