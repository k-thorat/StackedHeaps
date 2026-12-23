---
layout: post
title: "Avoid invalid states with enums - Stacked Heaps"
description: "Learn how to replace multiple Booleans and optionals with Swift enums, to avoid invalid states in your code. Includes code examples."
date: 2026-12-23
categories: [tech, software-engineering]
tags: [architecture, practices]
permalink: /avoid-invalid-states-with-enums/
---

# Avoid invalid states with enums

How many states can two Booleans hold? Four. How many does your feature actually have? Often it's three.

```
var isPlaying = false
var isPaused = false
```

What does it mean when both are `true`? It should never happen, but nothing stops it. One approach is to use an `enum`.

```
enum PlayerState {
    case stopped
    case playing
    case paused
}

var state: PlayerState = .stopped
```

Now there is one property to update and no way to be playing and paused at the same time.

## Loading and error states

This one is very common.

```
var isLoading = false
var items: [Item] = []
var error: Error?
```

Every time you start loading, you have to remember to clear the error. Miss it once and the screen shows a spinner and an error together. An `enum` with associated values keeps the state and its data together.

```
enum ViewState {
    case loading
    case loaded([Item])
    case failed(Error)
}
```

`switch` over it and the compiler makes sure every case is handled.

```
switch state {
case .loading:
    ProgressView()
case .loaded(let items) where items.isEmpty:
    Text("Nothing here yet")
case .loaded(let items):
    List(items) { item in
        Text(item.title)
    }
case .failed(let error):
    Text(error.localizedDescription)
}
```

Notice there is no `isEmpty` state. If you can infer a state from the data you already have, don't store it.

## Objects with mismatched data

What's wrong with this?

```
var title = ""

if isPhoto {
    title = "Photo"
} else if isVideo {
    title = "Video"
}

let attachment = Attachment(title: title, type: type)
```

`title` and `type` are set separately. You can end up with an empty title, or a "Photo" with a video type. What if, the title came from the type?

```
enum AttachmentType {
    case photo
    case video

    var title: String {
        switch self {
        case .photo: return "Photo"
        case .video: return "Video"
        }
    }
}

struct Attachment {
    let type: AttachmentType
}
```

Add a new type and the compiler tells you what's missing.

## Multiple properties for a single output

Think of a "What's new" screen. It needs both a title and a message.

```
var title: String?
var message: String?
```

What do you show if only one of them exists? Group them into one object.

```
struct ReleaseNote {
    let title: String
    let message: String
}

var releaseNote: ReleaseNote?
```

Either you have everything you need to show the screen or you don't.

In my opinion, if you find yourself writing `if a && !b`, it's worth checking whether `a` and `b` should be one thing. If your cases wrap different types, have a look at the [Either pattern](/either-pattern/).


{% include post-tags.html %}
