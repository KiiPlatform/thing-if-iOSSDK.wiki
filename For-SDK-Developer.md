## Release SDK
### Create a release branch
The release branch should contain the commits to be released. 
### Increase SDK version
thing-if SDK uses `agvtool` to manage version of thing-if SDK. For the details, please refer to [Apple Doc](https://developer.apple.com/library/ios/qa/qa1827/_index.html)

thing-if SDK keep build number(version) same as version number(marketing-version). 

- check current SDK version. 

```
$ agvtool what-version #get build number
$ agvtool what-marketing-version #get version number
```

- increase SDK version. Assume that you want to release 1.0.0

```
$ agvtool new-version -all 1.0.0
$ agvtool new-marketing-version 1.0.0
```

- **change version and tag info in `ThingIFSDK.podspec`**

- commit these above change

### Create a new tag
When the release branch is ready to be release. Create a tag for the release. The tag should be consistent with version number, and with prefix 'v' 

Assume you want to release `1.0.0`, the tag should be `v1.0.0`

```
$ git tag -a v1.0.0
$ git push origin --tags #push the new tag to github
```
### Merge PR to master branch
You should create PRs for this release branch. Then merge it to develop and master branch

### API documentation generation

API document is generated with [Jazzy](https://github.com/realm/jazzy). You can install Jazzy with [gem](https://rubygems.org/) using the following command:

```bash
$ sudo gem install jazzy
```

After installing Jazzy, you can generate API document with following command:

```bash
$ cd ThingIFSDK
$ make doc
```

If you fails to generate API document with following error message:

```bash
/usr/local/lib/ruby/gems/2.2.0/gems/jazzy-0.5.0/lib/jazzy/sourcekitten.rb:137:in `run_sourcekitten': Unable to find an Xcode with swift version 2. (RuntimeError)
```

You need to modify ThingIFSDK/Documentation/jazzy-options.js. You should change `swift-version` according to your environment. You can check swift version of you environment with following command:

```bash
$ xcrun swift -version
```
