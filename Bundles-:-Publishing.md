## Publishing a bundle

- Head over to the [MacForge plugin repository](https://github.com/w0lfschild/macplugins)
- [Fork](https://github.com/w0lfschild/macplugins/fork) the project
- Add your compiled and zipped plugin to the bundles folder
- Edit packages.plist to include your submission
    - Every package uses this format : [example](https://github.com/w0lfschild/myRepo/blob/master/demoRepo/packages.plist)

```
Dict:
    key: bundleID
        Dict:
            key: apps
            key: author
            key: compat
            key: contact
            key: date
            key: description
            key: donate
            key: filename (required)
            key: homepage
            key: name (required)
            key: package (required)
            key: price
            key: size
            key: target
            key-array: targets
                Dict:
                    key: BundleIdentifier
            key: version (required)
            key: webpage
```

- Submit a [pull request](https://github.com/w0lfschild/macplugins/compare)