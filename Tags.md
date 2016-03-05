###When to tag?
Every time you push to production (except you have a continuously delivering environment where each push is automatically delivered into production). Tags are needed to keep track of production releases.

###Usage
There are three different types of tags: lightweight, signed and annotated. In most occasions we will use annotated.

`git tag -a v1.2.0 -m 'Awesome tag message'`

While pushing tags will not be automatically pushed. Use `git push --tags`

###Format of tags
Consider `v1.2.3`. The tag name may be split as 'major.minor.patch'. 
* major is used for substantial changes to an application (that are often break the compatibility); 
* minor is used to capture new user value functionality;
* patch is used for bug fixes.

###Deleting
`git tag -d <tag>`
`git push origin :refs/tags/<tag>`

[More info](http://semver.org/) 