PR [#295](https://github.com/intelsdi-x/pulse/pull/295) added the ability for anyone on the team to push a release of Pulse to intelsdi-x/pulse. By running "make release", make will attempt to build Pulse on your machine for both Mac OS X (64bit) and Linux (64 bit). Thanks to golang compilers cross compilation feature, adding new targets will be trivial.

## TL;DR
```
make release TAG=0.2.0 RELEASE=prerelease
```

## The boring details

### Requirements
(Currently only tested from Mac OS X and you have a valid GOPATH setup)

1. brew install go --with-cc-all   (This will install go with cross compilation support on your laptop)
1. go get github.com/intelsdi-x/github-release (cd to this directory and run make install)
1. Configure an OAUTH token for your Github account (https://help.github.com/articles/creating-an-access-token-for-command-line-use/)
1. Save your OAUTH token to whatever you use for passwords (I figured I should just point this out)
1. Create three ENV variables
   * GITHUB_TOKEN="OAUTH Token"
   * GITHUB_USER="your github user account"
   * GITHUB_REPO=pulse
1. Be on HEAD of master branch for pulse
1. You have current tags for pulse (git fetch --tags)

### How to cut release

```
make release (TAG=version) (RELEASE=prerelease)
```

By default, TAG and RELEASE are optional. If TAG is not set, the tag will be set to the output of git describe which is the last tag plus number of commits since tag plus last commit hash. If RELEASE is left off, then the release pushed to Github will be labeled as the latest release and not a prerelease.

### How does it work?

When running the script, a new directory will be added under build titled "release". When a release is finished being built, you will see a direction structure as such
```
.
├── darwin-amd64
│   └── pulse-0.2.0-rc5
│       ├── bin
│       │   ├── pulsectl
│       │   └── pulsed
│       └── plugin
│           ├── pulse-collector-dummy1
│           ├── pulse-collector-dummy2
│           ├── pulse-collector-facter
│           ├── pulse-collector-pcm
│           ├── pulse-collector-psutil
│           ├── pulse-processor-movingaverage
│           ├── pulse-processor-passthru
│           ├── pulse-publisher-file
│           ├── pulse-publisher-influxdb
│           ├── pulse-publisher-kafka
│           ├── pulse-publisher-rabbitmq
│           └── pulse-publisher-riemann
├── dist
│   └── 0.2.0-rc5
│       ├── pulse-0.2.0-rc5-darwin-amd64.tar.gz
│       ├── pulse-0.2.0-rc5-linux-amd64.tar.gz
│       ├── pulse-plugins-0.2.0-rc5-darwin-amd64.tar.gz
│       └── pulse-plugins-0.2.0-rc5-linux-amd64.tar.gz
└── linux-amd64
    └── pulse-0.2.0-rc5
        ├── bin
        │   ├── pulsectl
        │   └── pulsed
        └── plugin
            ├── pulse-collector-dummy1
            ├── pulse-collector-dummy2
            ├── pulse-collector-facter
            ├── pulse-collector-pcm
            ├── pulse-collector-psutil
            ├── pulse-processor-movingaverage
            ├── pulse-processor-passthru
            ├── pulse-publisher-file
            ├── pulse-publisher-influxdb
            ├── pulse-publisher-kafka
            ├── pulse-publisher-rabbitmq
            └── pulse-publisher-riemann
```

After the build is completed, tar archives are created and compressed for both the Pulse binaries (pulsed, pulsectl) and the Pulse plugins. These binaries are uploaded to the releases page on Github for easy consumption. When it creates the github release, it will set the description to the current range of commits from last tag to tag we are just creating. See https://github.com/geauxvirtual/pulse/releases/tag/0.2.0-rc1 for example.

### TODO (during BETA):
- Support building rpm, deb, etc files
- Windows support (did I just type that?)
- Add more CYA to the release script
- Support naming releases so we can be like the cool kids.

### ASSUMPTIONS: (huge right here)

First, I'm assuming you've read this far.
Second, THIS TOOL CURRENTLY ASSUMES YOU ARE ON THE MASTER BRANCH OF PULSE WHEN YOU RUN "make release TAG=x.y.z", AND THAT YOU HAVE PULLED DOWN ALL THE CURRENT TAGS. 

Thankfully, Github provides an easy way to delete a release should we not do it correctly (https://help.github.com/articles/editing-and-deleting-releases/#deleting-a-release).