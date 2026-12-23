---
layout: post
title: "Swift best practices checklist - Stacked Heaps"
description: "A living checklist of Swift best practices for state, errors, ownership, testing and dependencies."
date: 2026-12-24
categories: [tech, software-engineering]
tags: [practices, architecture, swift]
permalink: /swift-best-practices/
---

# Swift best practices checklist

These are the rules I try to follow when writing and reviewing Swift. They are defaults, not laws. I will keep updating this page.

## State

* Use one `enum` instead of several Booleans that describe one thing. [More](/avoid-invalid-states-with-enums/)
* Keep loading, loaded and error in one state, or derive it from the data you already have. [More](/avoid-invalid-states-with-enums/)
* Don't allow objects to be built with data that contradicts itself. [More](/avoid-invalid-states-with-enums/)
* Use one property for one output, not several that must agree.
* Prefer `switch` over `if else` chains on enums, and avoid `default` so the compiler flags new cases.

## Errors and optionals

* Don't make a value optional unless "no value" is a real, expected answer.
* When something can fail, `throw` or return an error state instead of `nil`.
* Throw errors that say what went wrong.
* Use `rethrows` when a function only passes on errors thrown by its closure parameter.
* In completion handler code, use `defer` so every path delivers a result. [Example from Swift with Vincent](https://www.swiftwithvincent.com/blog/how-to-make-a-completionhandler-much-safer)

## Ownership and access

* Don't set another object's properties directly. Call a function and let the owner make the change.
* Send events from child to parent with closures or delegates. Use `@Binding` for two-way SwiftUI values.
* Make things `private` unless something else needs them.
* A function should return a value or change state, not both. [More](/naming-in-software-engineering/)

## Types

* Use a `struct` unless you need shared identity or reference behaviour.
* Make classes `final` unless they are designed to be subclassed.
* Name your tuple values. [More](/naming-in-software-engineering/)
* Name protocols after the job, not the vendor. [More](/naming-in-software-engineering/)
* Avoid type names that clash with iOS or third-party frameworks. [More](/naming-in-software-engineering/)
* Check `array.indices.contains(index)` before using an index you don't control.
* Use dependency injection with a protocol to swap types, or an `Either` enum when you can't. [More](/either-pattern/)

## Concurrency and testing

* Never fix a timing problem with a delay. Wait for a callback, `await` or another real signal.
* Don't block the `MainActor`, in app code or in tests. Use `await`.
* Test against fixed data. Inject the current date instead of reading it.

## Dependencies and tooling

* Wrap third-party libraries behind your own protocol.
* Avoid mixing async/await, Rx and Combine in the same place. Convert at the boundary.
* Don't hardcode text or values that the API can change, such as a waiting period.
* Don't disable lint rules to get code through.
