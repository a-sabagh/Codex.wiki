# Description
tag is specific point in your commit history that functionality used to mark release point.
generally tags have this actions:
* Create tags
* Delete tags
* List tags
* Push tags
## Create Tag
in order to create tag you must have tow concept :
1. Annotation or tag name : `-a`
2. Message: `-m`
```
$ git tag -a <tagname> -m "<message>"
```
sample tag name is : v1.0
sample of message : "first release"
tag was created but not push in your remote. push tags is latest action.
## Delete tag
To delete a tag on your local repository you can use this command:
```
$ git tag -d <tagname>
```
tag was removed from local repository but not from remote server. in order to remove from your sever run this command:
```
git push origin --delete <tagname>
```