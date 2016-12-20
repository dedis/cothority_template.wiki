# Creating a new repository

To create a new repository using the ONet library, you can clone 
[cothority_template](https://github.com/dedis/cothority_template) into your own folder. To give it a new
name, the most simple way is to use the github-import-function: https://github.com/new/import -
then give https://github.com/dedis/cothority_template as the 'old repository URL' and
enter a new name, here we do a `my_new_app`. Once it's imported, you can clone it
to your computer:

```
mkdir -p $GOPATH/src/github/my_github_login
cd $GOPATH/src/github/my_github_login
git clone https://github.com/my_github_login my_new_app
cd my_new_app
./adjust_paths
git commit -am "cloned from DEDIS"
git push
```
