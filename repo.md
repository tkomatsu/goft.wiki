Handle your registered project repogitory

# list
Show project slug list thats team locked.
If you want it show more than 5 projects, add option `-L`.
### Usage
```sh
goft repo list [-L <limit>]
```

# clone
Clone project current repogitory.
If second argument is none, the name of a new directory to clone into is project slug (first argument).
### Usage
```sh
goft repo clone <project slug> [<directory>]
```


# path
Put project repogitory path to stdout.
### Usage
```sh
goft repo path <project slug>
```

### Example
```
$ git clone https://github.com/tkomatsu/webserv webserv && cd $_
Cloning into 'webserv'...
remote: Enumerating objects: 2363, done.
remote: Counting objects: 100% (1565/1565), done.
remote: Compressing objects: 100% (950/950), done.
remote: Total 2363 (delta 933), reused 1133 (delta 570), pack-reused 798
Receiving objects: 100% (2363/2363), 8.78 MiB | 4.30 MiB/s, done.
Resolving deltas: 100% (1495/1495), done.
$ git remote -v
origin	ssh://git@github.com/tkomatsu/webserv (fetch)
origin	ssh://git@github.com/tkomatsu/webserv (push)
$ git remote add intra `goft repo path webserv`
$ git remote -v
intra	git@vogsphere-v2.42tokyo.jp:vogsphere/intra-uuid-0583ad70-6dc4-43f2-8af7-f912bf5e4b2b-3638680 (fetch)
intra	git@vogsphere-v2.42tokyo.jp:vogsphere/intra-uuid-0583ad70-6dc4-43f2-8af7-f912bf5e4b2b-3638680 (push)
origin	ssh://git@github.com/tkomatsu/webserv (fetch)
origin	ssh://git@github.com/tkomatsu/webserv (push)
$ git push intra main
Enumerating objects: 2363, done.
Counting objects: 100% (2363/2363), done.
Delta compression using up to 8 threads
Compressing objects: 100% (792/792), done.
Writing objects: 100% (2363/2363), 8.78 MiB | 22.93 MiB/s, done.
Total 2363 (delta 1495), reused 2363 (delta 1495), pack-reused 0
remote: Resolving deltas: 100% (1495/1495), done.
remote: . Processing 1 references
remote: Processed 1 references in total
To vogsphere-v2.42tokyo.jp:vogsphere/intra-uuid-0583ad70-6dc4-43f2-8af7-f912bf5e4b2b-3638680
 * [new branch]      main -> main
```