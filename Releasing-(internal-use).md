# Wrapper
> :bulb: Note that angular-handsontable always uses [semver v2](http://semver.org/)

To release a new version of `angular-handsontable`:

1) Put all changes you consider ready for release to `develop` branch.

2) Make sure that you are logged as a valid user by typing:
```bash
npm whoami
```
If you are logged as `handsoncode` then you can generate release.

3) Generate new release:
```bash
npm run release
```

4) Make sure the branches `master`, `develop` and [npmjs](https://www.npmjs.com/package/hot-builder) are all updated with the latest version.

5) Update the release notes at https://github.com/handsontable/angular-handsontable/releases.

# Docs
Source branch for documentation is `gh-pages-src`. This Angular app uses angular-cli to serving and building. 
To release a new version of documentation:

1) Make changes into the `gh-pages-src` branch.

2) Make sure everything works well, preview changes using `npm run start`

3) Push your changes on the `gh-pages-src` branch.

4) Deploy changes into the `gh-pages` branch:
```bash
npm run deploy
```