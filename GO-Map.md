Welcome to the GO wiki!
# Chapter I: Initiation of Go
## Installation of Go version Manager (GVM)

### For ZSH Shell
`zsh < <(curl -s -S -L https://raw.githubusercontent.com/moovweb/gvm/master/binscripts/gvm-installer)`

### For Bash Shell
`bash < <(curl -s -S -L https://raw.githubusercontent.com/moovweb/gvm/master/binscripts/gvm-installer)`

### GO Installation with GVM
`
$ gvm install go1.16.5 -B
$ gvm use go1.16.5 --default

`
### Export GO Path
`[[ -s "$HOME/.gvm/scripts/gvm" ]] && source "$HOME/.gvm/scripts/gvm"
export GOPATH=$HOME/go
export GOBIN=$GOPATH/bin
export PATH=${PATH}:$GOBIN:$GOROOT/bin`
