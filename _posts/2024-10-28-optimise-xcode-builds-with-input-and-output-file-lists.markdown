---
layout: post
title: "Optimise Xcode builds with Input & Output file lists - Stacked Heaps"
description: "Speed up Xcode builds using input and output file lists in Run Scripts. Learn how to run scripts only when files change with practical examples and code."
date: 2024-11-10
categories: [tech, xcode, tools]
tags: [build, build-phase, run-script, performance]
permalink: /optimise-xcode-builds-with-input-and-output-file-lists/
---

# Optimise Xcode builds with Input & Output file lists

Xcode `Run Scripts` have one of the amazing feature to optimise build process. In my opinion, it is well known but frequently unused.

To get started, provide input file/files and output file/files in the `Run Script`. Also, check `Based on dependency analysis` option in the `Run Script`. The idea is to run the script only if the input has changed.

Newer versions of Xcode also have `User Script Sandboxing`. When it is on, a `Run Script` can only access the inputs and outputs you have declared. So the file list is now more than a performance hint.

It is important to understand purpose of your script to optimise build. Some examples would include running the script on specific file types or only on files that have changes.

I have written two simple scripts to facilitate a smooth start. One script builds list of files by file-type and other by changed files.

Use the script that suites your needs followed by script you want to run.

Create the file list before the build starts, not in the same `Run Script` that uses it. If the list is created inside that phase, a new file is not in the list yet, so Xcode can skip the phase and the list never gets updated.

## Create the file list in a scheme pre-action:

Go to `Product > Scheme > Edit Scheme > Build > Pre-actions`, add a `New Run Script Action` and select your target in `Provide build settings from`.

```
mkdir -p "$DERIVED_FILE_DIR"
"$PROJECT_DIR/Scripts/input_output_list_for_file_types.sh" SwiftFiles swift
```

A failing pre-action does not fail the build, so check the list was created the first time.

## Then your Run Script only runs your script:

```
"$PROJECT_DIR/Scripts/$YOUR_SCRIPT"
touch "$SCRIPT_OUTPUT_FILE_0"
```

* **Input File Lists:** the generated `SwiftFiles.xcfilelist`.
* **Input Files:** your script, and anything else it reads.
* **Output Files:** `$(DERIVED_FILE_DIR)/your_script.stamp`. Use a name the list script does not write to.

## Xcode - Run Script:

![Run Script with input file list and output file]({{ '/assets/images/Xcode_RunScript_InputOutput_FileList.png' | relative_url }})

## Create list by file-types:

```
$PROJECT_DIR/$SCRIPT_LOCATION/input_output_list_for_file_types.sh $FILE_NAME "$TYPE_1 $TYPE_2"
```

{% gist k-thorat/53d67ad0d75ba5d2992939d7fc85c104 %}


## Create list of changed files:

Note that `git diff --name-only` misses staged and new files, and its paths start at the repository root. From your project folder, this covers both:

```
{ git diff --name-only --relative --diff-filter=d HEAD; git ls-files --others --exclude-standard; } | sort -u
```

{% gist k-thorat/40bbc062e797f7d4a5b63d1c0dc31621 %}


{% include post-tags.html %}
