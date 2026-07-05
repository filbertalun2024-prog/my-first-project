  109    nvm arch                     : Show if node is running in 32 or 64 bit mode.
  110    nvm current                  : Display active version.
  111    nvm debug                    : Check the NVM4W process for known problems (troubleshooter).
  112    nvm install <version> [arch] : The version can be a specific version, "latest" for the latest current version, or "lts" for the
  113                                   most recent LTS version. Optionally specify whether to install the 32 or 64 bit version (defaults
  114                                   to system arch). Set [arch] to "all" to install 32 AND 64 bit versions.
  115                                   Add --insecure to the end of this command to bypass SSL validation of the remote download server.
  116    nvm list [available]         : List the node.js installations. Type "available" at the end to see what can be installed. Aliased as ls.
  117    nvm on                       : Enable node.js version management.
  118    nvm off                      : Disable node.js version management.
  119    nvm proxy [url]              : Set a proxy to use for downloads. Leave [url] blank to see the current proxy.
  120                                   Set [url] to "none" to remove the proxy.
  121    nvm node_mirror [url]        : Set the node mirror. Defaults to https://nodejs.org/dist/. Leave [url] blank to use default url.
  122    nvm npm_mirror [url]         : Set the npm mirror. Defaults to https://github.com/npm/cli/archive/. Leave [url] blank to default url.
  123    nvm uninstall <version>      : The version must be a specific version.
  124    nvm upgrade                  : Update nvm to the latest version. Manual rollback available for 7 days after upgrade.
  125    nvm use [version] [arch]     : Switch to use the specified version. Optionally use "latest", "lts", or "newest".
  126                                   "newest" is the latest installed version. Optionally specify 32/64bit architecture.
  127                                   nvm use <arch> will continue using the selected version, but switch to 32/64 bit mode.
  128    nvm reinstall <version>      : A shortcut method to clean and reinstall a specific version.
  129    nvm root [path]              : Set the directory where nvm should store different versions of node.js.
  130                                   If <path> is not set, the current root will be displayed.
  131    nvm subscribe [--]<topic>    : Subscribe to desktop notifications.
  132                                   Valid topics: lts, current, nvm4w, author
  133    nvm unsubscribe [--]<topic>  : Unsubscribe from desktop notifications.
  134                                   Valid topics: lts, current, nvm4w, author
  135    nvm [--]version              : Displays the current running version of nvm for Windows. Aliased as v.
  136  cls
  137  clean
  138  lear
  139  clear
  140  ng version
  141  nvm use 22
  142  nvm uninstall 24.14.1
  143  node -v
  144  rm -rf .angular
  145  rm -rf "/c/Program Files/nodejs"
  146  history 50 > troubleshoot-log.md
  147  git add troubleshoot-log.md
  148  cd troubleshoot-log.md 
  149  git commit -m "docs: save terminal history and angular v22 upgrade notes"
  150  mv troubleshoot-log.md 
  151  mv ~/troubleshoot-log.md 
  152  mv ~/troubleshoot-log.md ./
  153  git add troubleshoot-log.md
  154  pwd
  155  ls -la
  156  git init
  157  git remote add origin https://github.com/filbertalun2024-prog/my-first-project.git
  158  history 50 > troubleshoot-log.md
