##Current progress
|Name|Status|Link(s)|
|------|--------|-----------|
| rpm | finish | [rpm.go](https://github.com/coreos/clair/blob/master/worker/detectors/packages/rpm.go) |
| dpkg | finish | [dpkg.go](https://github.com/coreos/clair/blob/master/worker/detectors/packages/dpkg.go) |
| pacman | under review | [PR#60](https://github.com/coreos/clair/pull/60) |
| Node | in progress | [npm.go](https://github.com/liangchenye/clair/blob/pkg/worker/detectors/packages/npm.go) |
| python | new |  |
| gem | new |  |

###Status
["new", "in progress", "under review", "finish"]

##Proposal of adding a new package manager
1. Check the 'current progress' chart
2. Add the name with a 'new' status if a package manager was not listed
3. File an issue on a package manager with a 'new' status, change the status to 'in progress' and add your project URL to the link
4. Send PR and change the link to the PR url
5. Change the status to 'finish' and change the link to the file url in this repo.
