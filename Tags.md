###When to tag?
Every time you push to production (except you have a continuously delivering environment where each push is automatically delivered into production). Tags are needed to keep track of production releases.

###Usage
There are three different types of tags: lightweight, signed and annotated. In most occasions we will use annotated.

`git tag -a v1.2.0 -m 'Awesome tag message'`

While pushing tags will not be automatically pushed. Use `git push --tags`