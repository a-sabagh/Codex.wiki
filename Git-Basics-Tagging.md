# Description
the tag is a specific point in your commit history that functionality used to mark release point.
generally, tags have these actions:
* Create tags
* Delete tags
* List tags
* Push tags
* Check out tags
# Create Tag
in order to create a tag you must have tow concept :
1. Annotation or tag name: `-a`
2. Message: `-m`
3. Commit hash: if you leave this option tag is linked to the last commit.
```
$ git tag -a <tagname> -m "<message>" <commithash>
```
a sample tag name is: v1.0
a sample of a message: "first release"
the tag was created but not push in your remote. push tags are the latest action.
# Delete tag
To delete a tag on your local repository you can use this command:
```
$ git tag -d <tagname>
```
the tag was removed from the local repository but not from the remote server. in order to remove from your server run this command:
```
$ git push <remotename> --delete <tagname>
```
# List tags
you can show all tags like branch by using this command (show tags annotation):
```
$ git tag
```
show verbose about special tag:
```
$ git show <tagname>
```
# Check out tags
Tags are like commit(both of them can have a message and be can check out). if you want to see your application in some point of commits using tags you run this command:
```
$ git checkout <tagname>
```
after running this command HEAD is a point to <tagname>. each tag is linked to special commit. 
# Push tags
To push your tags you can run this command:
```
$ git push <remote> --tags
```