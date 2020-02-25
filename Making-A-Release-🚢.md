How do I make a release?

- create a new branch called `version-bump-{new version}` such as `version-bump-1.2.1`.
- push that branch to github, it needs to be on github for `lerna` to work. 
- execute `yarn lerna version patch` (other options are `major`, `minor` as in v{major}.{minor}.{patch}). This will create a tag locally and on remote origin, and update all the nested package json versions to the next major, minor, or patch version. It will also automatically commit and push these changes, so if you open up github you'll see that your new branch already has changes. 
- It will prompt you "Do you want to create these new versions?". Go ahead and answer yes if the versions are correct. Lerna will then do its thing. 
- Make a PR for that branch, request reviews, merge it. 
-  [Make a draft release using the github UI](https://github.com/BlueBrain/nexus-js/releases/new) and select the tag that was recently created, the tag will be named like `v1.2.1` or whatever your new version was. Make sure you include a description with new features and latest changes, [look to other release notes for an example](https://github.com/BlueBrain/nexus-js/releases). 
- Click the big shiny Publish button!
- Go get a beer! You did it! 
