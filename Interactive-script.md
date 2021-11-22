Append them to `~/.zshrc` or `~/.bashrc`.
You can use `ftbrowse` and `ftclone`.
```sh
function ftbrowse() {
  if [ -z $1 ]; then
    list=$(goft repo list)
  else
    list=$(goft repo list -L $1)
  fi
  echo "$list" | awk '{printf "%2d%s\n", NR, " : "$1}'
  echo -ne "\nselect index\n$> "
  read index

  if [ -z $index ]; then
    return
  fi
  goft browse $(echo "$list" | awk -v idx=$index 'NR==idx{print}')
}
```
```sh
function ftclone () {
  if [ -z $1 ]; then
    list=$(goft repo list)
  else
    list=$(goft repo list -L $1)
  fi
  echo "$list" | awk '{printf "%2d%s\n", NR, " : "$1}'
  echo -ne "\nselect index\n$> "
  read index

  if [ -z $index ]; then
    return
  fi
  echo -ne "dir name\n$> "
  read name
  if [ -z $name ]; then
    goft repo clone $(echo "$list" | awk -v idx=$index 'NR==idx{print}')
  else
    goft repo clone $(echo "$list" | awk -v idx=$index 'NR==idx{print}') $name
  fi
}
```