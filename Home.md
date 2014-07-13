## Merge FHB-Fork with WLC-Original
### Configuring a remote for a fork (only once)
On Terminal: Check if the remote upstream already exists
```
git remote -v
# origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
# origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
```
If not (like above) add one
`git remote add upstream https://github.com/bennyn/wlc-webapp.git`
Double-Check remote upstream is created
```
git remote -v
# origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
# origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
# upstream  https://github.com/bennyn/wlc-webapp.git (fetch)
# upstream  https://github.com/bennyn/wlc-webapp.git (push)
```

### Merging the upstream-branch with the fork
```
git fetch upstream
# remote: Counting objects: 75, done.
# remote: Compressing objects: 100% (53/53), done.
# remote: Total 62 (delta 27), reused 44 (delta 9)
# Unpacking objects: 100% (62/62), done.
# From https://github.com/bennyn/wlc-webapp
#  * [new branch]      master     -> upstream/master
```
Check out the forks master
```
git checkout master
# Switched to branch 'master'
```
Merge the upstream-branch with the fork on terminal or in any other software (Link: [NetBeans Merge](https://netbeans.org/kb/docs/ide/git.html#branchMerge))
```
git merge upstream/master
# Updating a422352..5fdff0f
# Fast-forward
#  README                    |    9 -------
#  README.md                 |    7 ++++++
#  2 files changed, 7 insertions(+), 9 deletions(-)
#  delete mode 100644 README
#  create mode 100644 README.md
```

Unfortunately there are some things left:
```
PlaylistTest - comment in Difficulty
PlaylistDTO - comment in Difficulty
RestV1 DTOMapper - comment in Difficulty
RestV1 CategoryResourceIT - change url .../service/.. to .../fhb/...
RestV1 PlaylistResourceIT - change url .../service/.. to .../fhb/...
RestV1 VideoResourceIT - change url .../service/.. to .../fhb/...
PlaylistTest.properties - revert JSON with difficulty from history
```

DONE