# [BNRDeferred](https://cocoapods.org/pods/BNRDeferred)
[mcomella] I used BNRDeferred 3.0 beta for Swift 3 in another mozilla project ([Prox][]). A few issues I ran into:
* You can't return an optional type in a deferred so [we had to wrap it in a non-optional type](https://github.com/mozilla-mobile/prox/blob/e94cb285da81ebb6a51ef7ef0c4738c6c6de4401/Prox/Prox/Data/DatabaseResult.swift)
* It could be hard to keep track of which threads the callbacks would run on so be deliberate
* `allFilled` didn't always work correctly for some reason (maybe related to optionals)

[Prox]: https://github.com/mozilla-mobile/prox/