---
layout: post
title: "Errors, not optionals in Swift - Stacked Heaps"
description: "Learn when to throw an error instead of returning an optional in Swift, and how to use rethrows and defer. Includes code examples."
date: 2026-12-25
categories: [tech, software-engineering]
tags: [practices, swift]
permalink: /errors-not-optionals/
---

# Errors, not optionals

Your function returns `nil`. Why? Was there no data, was it the wrong format or did the network fail? The caller can't tell.

```
func user(from data: Data) -> User? {
    try? JSONDecoder().decode(User.self, from: data)
}
```

`try?` throws away the one thing that would help you fix it. One approach is to let the error through.

```
func user(from data: Data) throws -> User {
    try JSONDecoder().decode(User.self, from: data)
}
```

Now the caller gets a `User` or a reason why not.

## When is an optional fine?

When "no value" is a normal answer. A user may not have a middle name, and that isn't an error.

```
var middleName: String?
```

If `nil` means something went wrong, throw instead.

## Throw meaningful errors

A single `somethingWentWrong` is not much better than `nil`. Name the cases after what the caller can act on.

```
enum CouponError: Error {
    case expired
    case alreadyUsed
    case belowMinimumSpend(Decimal)
}
```

```
do {
    try apply(coupon)
} catch CouponError.belowMinimumSpend(let minimum) {
    showMessage("Spend at least \(minimum) to use this coupon.")
} catch CouponError.expired {
    showMessage("This coupon has expired.")
} catch {
    showMessage("This coupon can't be used.")
}
```

The same applies to your API. A response with a clear error state is easier to work with than one with missing fields.

## rethrows

Sometimes a function doesn't fail on its own, but the closure you pass to it might. Mark it `rethrows`.

```
func logged<T>(_ work: () throws -> T) rethrows -> T {
    print("Started")
    defer { print("Finished") }
    return try work()
}

let count = logged { items.count }          // no try needed
let currentUser = try logged { try user(from: data) }
```

The caller only has to write `try` when the closure can throw.

## Always deliver a result

With completion handlers, it is easy to `return` early and forget to call `completion`. The screen then keeps loading forever. Declare the result first and call `completion` in a `defer`.

```
func loadUser(from url: URL, completion: @escaping (Result<User, Error>) -> Void) {
    URLSession.shared.dataTask(with: url) { data, _, error in
        let result: Result<User, Error>
        defer { completion(result) }

        guard let data else {
            result = .failure(error ?? URLError(.badServerResponse))
            return
        }

        do {
            result = .success(try JSONDecoder().decode(User.self, from: data))
        } catch {
            result = .failure(error)
        }
    }.resume()
}
```

If any path forgets to set `result`, it won't compile. I learnt this one from [Swift with Vincent](https://www.swiftwithvincent.com/blog/how-to-make-a-completionhandler-much-safer). If you can use `async throws`, even better, as the compiler already makes you return or throw.

In my opinion, an optional should answer "is there a value?", not "did it work?".


{% include post-tags.html %}
