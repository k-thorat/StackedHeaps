---
layout: post
title: "Restrict changes in Xcode Build Settings - Stacked Heaps"
description: "Prevent accidental Xcode build settings changes using xcconfig files. Learn how to detect modifications in pbxproj with a simple shell script for Xcode projects."
date: 2024-04-12
categories: [tech, xcode, tools]
tags: [build-settings, build-phase, run-script, practices] 
permalink: /restrict-changes-in-xcode-build-settings/
---

# Restrict changes in Xcode Build Settings

We use Xcode [**Build Settings**](https://developer.apple.com/documentation/xcode/adding-a-build-configuration-file-to-your-project/#) to update project to our preferences.

`Build Settings` are available for every `Target` and `Project` in your workspace/project. 

I often find myself falling into one common pitfall: Project - Build Settings are overridden by Target. So you could be looking at a Project setting and not realizing it is overridden in Target.

Fortunately, Xcode provides a way to see customized settings. However they could be easily lost in the pool of settings.

All your settings are stored in `*.xcodeproj/*.pbxproj`. It also contains changes like add/move/remove a file or group, build phases, package dependencies, test target settings and more. Xcode 27 also supports a JSON project format, [`*.xcproj`](https://developer.apple.com/documentation/xcode/updating-your-xcode-project-configuration-file-format), which is the default for new projects from Xcode 27.2.

One way to solve this is to keep build settigns changes in `*.xcconfig` files. All your settings are out of `*.xcodeproj/*.pbxproj` and code reviews are lot more simpler. 

Great! So we decided to use xcconfig. How do we stop everyone from making changes to build settings? Complexities of the `*.xcodeproj/*.pbxproj` format make it unreliable to review build settings changes in a PR. `xcodebuild` command line option doesn't have anything that helps our cause. 

Let's explore other options.

#### Parse `pbxproj` and review build setting changes.
One of the popular tool is [Xcodeproj](https://github.com/CocoaPods/Xcodeproj). We can use Xcodeproj and other Ruby tools to write a script that will find build setting changes. 
- Adds dependency on third-party tool and overhead of managing Ruby environment. If you already using Ruby then it could be a promising option. 

#### Generate `*.xcodeproj/*.pbxproj`. 
Tools like [XcodeGen](https://github.com/yonaskolb/XcodeGen) help to create `xcodeproj` with a script. It will force use to move all our settings in Xcconfig. Xcodegen` comes with features like using directory structure for project. This is a great tool and would recommended as a best practice.
- Adds dependency on third-party tool. If you are not interested in the other features provided by the tool, it could be overkill.

#### Write a shell script to find changes in build settings.
Simplest option, only needs `git` and `python3`. You own and maintain the script.


After listing down above options, I started working on a shell script. I looked at the project files and git changes on updating a setting.

Empty build settings:

```
# project.pbxproj
buildSettings = {
};

# project.xcproj
"build-settings": {}
```

Modified build settings:

```
# project.pbxproj
buildSettings = {
    $SETTINGS_NAME1 = $VALUE1;
    $SETTINGS_NAME2 = $VALUE2;
};

# project.xcproj
"build-settings": {
    "$SETTINGS_NAME1": "$VALUE1"
}
```

It was clear what the script should do. An empty block is fine and anything inside a block fails the check.

My first version counted lines with `sed`. It was simple, but it relied on how the file was laid out. The script now uses a small Python parser inside the shell script. It skips comments, so braces in comments or strings don't confuse it, and it prints the line number of every setting it finds.

It checks every tracked project in your repository, or only the paths you give it.

```
./restrict_build_settings_changes.sh
./restrict_build_settings_changes.sh App.xcodeproj
```

Here is the entire script.

<script src="https://gist.github.com/k-thorat/528106b9e34ec6079ba1172db3f1c9b8.js"></script>


{% include post-tags.html %}