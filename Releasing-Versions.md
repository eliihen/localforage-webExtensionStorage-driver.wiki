> For maintainers with npm push priviliges

1. Merge any changes you want to include on the release to `master`
2. Update `CHANGELOG` with the changes and `package.json` with the new version number
3. Run `yarn && yarn test` for good measure
4. Commit and tag release with `git tag X.Y.Z`
5. Run `npm publish` to publish to npmjs.com
6. Push updated CHANGELOG and version number to GitHub by running `git push --tags origin master`
7. Draft a release in GitHub targeting the pushed tag, then upload the `browser.js` file in your project to that release
8. Celebrate!