# ArxivKit

Swift DSL wrapper for [arXiv API](https://arxiv.org/help/api/).

This project is not affiliated with [arXiv.org](https://arxiv.org). 

## Supported Platforms

Minimal version of Swift required for building the package is 5.3. Following platforms are supported:

- macOS (from v11.0)
- iOS, iPadOS, Mac Catalyst (from v14.0)
- Linux (tested on Ubuntu 20.04)

## Installation

To use in an Xcode project, add `https://github.com/ivicamil/ArxivKit.git` as package dependency as explained in [Apple developer documentation](https://developer.apple.com/documentation/xcode/adding_package_dependencies_to_your_app).

In [package-based](https://swift.org/package-manager/) projects, add `ArxivKit` dependency to `Package.swift` as explained bellow: 

```swift
// swift-tools-version:5.3

import PackageDescription

let package = Package(
    name: "ProjectName",
    platforms: [],
    dependencies: [
        // Replace the version string with your own desired minimal version.
        .package(url: "https://github.com/ivicamil/ArxivKit.git", from: "2.0.0")
    ],
    targets: [
        .target(
            name: "ProjectName",
            dependencies: ["ArxivKit"])
    ]
)
```

## Usage

### Networking

`ArxivKit` uses `URLSession` for sending API requests. It is strongly recommended to reuse a single session instance for multiple related tasks. For detailed information about creating, configuring and using `URLSession` and related APIs see [Apple Developer documentation for the class](https://developer.apple.com/documentation/foundation/urlsession). In many cases, including all the examples from this document, a session with default configuration is enough:

```swift
let session = URLSession(configuration: .default)
```
or

```swift
let session = URLSession(configuration: .default, delegate: nil, delegateQueue: .main)
```

`ArxivKit` defines convenience extension methods on `URLSession` and `ArxivRequest` that create `URLSessionDataTask` for sending arXiv API requests and parsing received response. In more advanced cases, clients can implement their own custom networking layer and still use this library as a Domain Specific Language for constructing `ArxivRequest` values. In that case, `ArxivParser` can be used for parsing raw API responses to `ArxivReponse` values.

### Arxiv Query

`ArxivQuery` type specifies different possible information that can be searched on [arXiv](https://arxiv.org). `ArxivQuery` conforms to `ArxivRequest` protocol and it can be used to create and run fetch tasks. Before fetching, an `ArxivRequest` can be configured with various modifier methods to define desired number of articles per page, sorting order and criterion etc.

`ArxivKit` enables construction of all the search queries available in Arxiv API. Articles can be searched for a term in any of the available fields, by arXiv subject or by publication and update dates. All the subjects are available as constants under following namespaces:

- `Physics`
- `Astrophysics`
- `CondensedMatter`
- `NonlinearSciences`
- `OtherPhysicsSubjects`
- `Mathematics`
- `ComputerScience`
- `QuantitativeBiology`
- `ElectricalEngineeringAndSystemsScience`
- `Statistics`
- `QuantitativeFinance`
- `Economy`

Queries are constructed by using an embedded Domain Specific Language created with Swift feature called [Result Builders](https://github.com/apple/swift-evolution/blob/main/proposals/0289-result-builders.md), that was first used in Apple's [SwiftUI Framework](https://developer.apple.com/xcode/swiftui/). The DSL enables creating arbitrarily complex query trees by using an intuitive syntax. 

After a query is constructed and configured, `fetch(using:completion:)` or other related methods can be used to construct and run a fetch task. If no error occurs, fetch task returns an `ArxivResponse`, a parsed arXiv API atom feed. The response stores various metadata and a list of `ArxivEntry` values. Each entry stores information about a single arXiv article, such as its title, abstract, authors, PDF link etc.

Bellow are some of the common use scenarios. For detailed explanation of all available APIs, see [included documentation](#complete-documentation).

### Performing Search

```swift
term("electron").fetch(using: session) { result in
    switch result {
    case let .success(response):
        let articles = response.entries
        print("Found \(response.totalResults) articles")
        print()
        print(articles.map { $0.title }.joined(separator: "\n\n"))
    case let .failure(error):
        print("Could not fetch articles: \(error.localizedDescription)")
    }
}
```
### Simple Queries

```swift
term("dft")
term("dft", in: .title)
term("dft", in: .abstract)
term("Feynman", in: .authors)
term("20 pages", in: .comment)
term("AMS", in: .journalReference)

subject(Physics.computationalPhysics)

submitted(in: .past(.month))
lastUpdated(in: .past(5, unit: .day))
```

### Complex Queries

``` swift
all {
    any {
        term("dft", in: .title)
        term(#""ab initio""#, in: .title)
    }
    subject(Physics.computationalPhysics)
}
.excluding {
    term("conductivity", in: .title)
}
```

### Fetching Specific Articles

```swift
ArxivIdList("2101.02212", "2101.02215")
    .fetch(using: session) { result in
        // Do something with the result
    }
```

### Fetching All Versions of an Article

```swift
let entry: ArxivEntry = ...

ArxivIdList(ids: entry.allVersionsIDs)
    .fetch(using: session) { result in
        // Do something with the result
    }
```

### Paging Example

```swift
var currentResponse: ArxivResponse?

func fetchElectronArticles(startIndex i: Int) {
    term("electron")
        .itemsPerPage(20)
        .startIndex(i)
        .fetch(using: session) { result in
            switch result {
            case let .success(response):
                currentResponse = response
                print("Page \(response.currentPage) fetched.")
            case let .failure(error):
                // Deal with error
            }
        }
}

// Fetch the first page
fetchElectronArticles(startIndex: 0)

// When we are sure that the first page is fetched, we can fetch the second page
if let response = currentResponse, let secondPageIndex = response.nextPageStartIndex {
    fetchElectronArticles(startIndex: secondPageIndex)
}
```

### Configuring Request

```swift

term("electron")
    .sorted(by: .relevance)
    .sortingOrder(.descending)
    .itemsPerPage(20)
    .startIndex(60)
    .fetch(using: session) { result in
        // Do something with the result
    }
```

### Advanced Processing of `ArxivKit` Results wtih Combine (Apple Platforms Only)

On Apple platforms, Combine framework can be used for advanced processing of URL Session data task results, as explained in [this Apple Developer Documentation article](https://developer.apple.com/documentation/foundation/urlsession/processing_url_session_data_task_results_with_combine). `ArxivKit` works naturally with `Combine`. Bellow is a simple example of creating a publisher for receiving arXiv API results and subscribing to it:

```swift
import Combine

var cancelable: AnyCancellable?

cancelable = session
    .dataTaskPublisher(for: term("electronic configuration").url)
    .tryMap(ArxivParser().parse)
    .receive(on: DispatchQueue.main)
    .sink(
        receiveCompletion: { completion in
            let outcome: String
            switch completion {
            case .finished:
                outcome = "successfully"
            case let .failure(error):
                outcome = "with error: \(error)"
            }
            print("Publisher completed \(outcome).")
        },
        receiveValue: { response in
            print ("Received arXiv feed:\n\n \(response)\n")
        }
    )
```

## License

`ArxivKit` is released under [MIT license](LICENSE). For terms and conditions of using the arXiv API itself see [arXiv API Help](https://arxiv.org/help/api).

# Complete Documentation

## Types

  - [ArxivURLError](./ArxivURLError):
    A URL error that can be passed to arXiv fetch task completion handler.
  - [ArxivServerError](./ArxivServerError):
    A server error that can be passed to arXiv fetch task completion handler.
  - [ArxivAPIError](./ArxivAPIError):
    An error  returned by arXiv API call.
  - [ArxivParserError](./ArxivParserError):
    An `ArxivParser` error.
  - [PastPeriodFromNow](./PastPeriodFromNow):
    Represents a period from point in the past to now, defined in days,weeks, months or years.
  - [PastPeriodFromNow.CalendarUnit](./PastPeriodFromNow_CalendarUnit):
    Calendar components for constructing a period.
  - [ArxivEntry](./ArxivEntry):
    A single parsed `entry` element from arXiv API reponse.
  - [ArxivEntry.Author](./ArxivEntry_Author):
    A single parsed `author` element from arXiv API reponse.
  - [ArxivParser](./ArxivParser):
    A parser for arXiv API atom feed.
  - [ArxivResponse](./ArxivResponse):
    A parsed arXiv API reponse.
  - [ArxivQuery](./ArxivQuery):
    Specifies search criteria for arXiv request.
  - [ArxivQuery.Field](./ArxivQuery_Field):
    Used to restrict term search to specific article field.
  - [ArxivQueryBuilder](./ArxivQueryBuilder):
    A custom parameter attribute that constructs query list from closures.
  - [ArxivIdList](./ArxivIdList):
    A list of arXiv article identifiers.
  - [ArxivRequestSpecification](./ArxivRequestSpecification):
    A full sppecification of an arXiv API request.
  - [ArxivRequestSpecification.SortingCriterion](./ArxivRequestSpecification_SortingCriterion):
    Specifies sorting criteria for  articles returned by API calls.
  - [ArxivRequestSpecification.SortingOrder](./ArxivRequestSpecification_SortingOrder):
    Specifies sorting order for articles returned by API calls.
  - [OtherPhysicsSubjects](./OtherPhysicsSubjects):
    Namespace for physics subject that are not classified under Physics, Astrophysics, Condensed Matter or Nonlinear Sciences.
  - [CondensedMatter](./CondensedMatter):
    Namespace for Condensed Matter subject constants.
  - [Economy](./Economy):
    Namespace for Economy subject constants.
  - [Statistics](./Statistics):
    Namespace for Statistics subject constants.
  - [ComputerScience](./ComputerScience):
    Namespace for Compute Science subject constants.
  - [Astrophysics](./Astrophysics):
    Namespace for Astrophysics subject constants.
  - [ElectricalEngineeringAndSystemsScience](./ElectricalEngineeringAndSystemsScience):
    Namespace for Electrical Engineering And Systems Science subject constants.
  - [QuantitativeBiology](./QuantitativeBiology):
    Namespace for Quantitative Biology subject constants.
  - [Mathematics](./Mathematics):
    Namespace for Mathematics subject constants.
  - [QuantitativeFinance](./QuantitativeFinance):
    Namespace for Quantitative Finance subject constants.
  - [Physics](./Physics):
    Namespace for Physics subject constants.
  - [NonlinearSciences](./NonlinearSciences):
    Namespace for Physics Nonlinear Sciences constants.
  - [ArxivSubject](./ArxivSubject):
    Representation of a single searchable arXiv subject.
  - [SubjectTree](./SubjectTree):
    Recursive tree structure used for grouping arXiv subjects.

## Protocols

  - [ArxivRequest](./ArxivRequest):
    A type providing specification of aXiv API request.

## Extensions

  - [URLSession](./URLSession):
    Convenience methods for creating URL data tasks for arXiv requests.

## Global Typealiases

  - [ArxivFetchTaskCompetionHandler](./ArxivFetchTaskCompetionHandler):
    Fetch task completion handler.
  - [ArxivFetchResultKeypath](./ArxivFetchResultKeypath):
    A keypath for storing fetch task results.

## Global Functions

  - [term(\_:​in:​)](./term\(_:in:\)):
    Returns a query for retrieving the articles containing provided term in the specified field.
  - [subject(\_:​)](./subject\(_:\)):
    Returns a query for retrieving  the articles categorised under provided arXiv subject.
  - [submitted(in:​)](./submitted\(in:\)):
    Returns a query for retrieving the articles whose first version was published in provided interval.
  - [lastUpdated(in:​)](./lastUpdated\(in:\)):
    Returns a query for retrieving the articles whose most recent version was published in provided interval.
  - [submitted(in:​)](./submitted\(in:\)):
    Returns a query for retrieving the articles whose most recent version was published in provided interval.
  - [lastUpdated(in:​)](./lastUpdated\(in:\)):
    Returns a query for retrieving the articles whose most recent version was published in provided time period.
  - [all(\_:​)](./all\(_:\)):
    Returns a new query for retrieving the articles matching **ALL** of the provided subqueries.
  - [any(\_:​)](./any\(_:\)):
    Returns a query for retrieving the articles matching **ANY** of the provided subqueries.

## Global Variables

  - [empty](./empty):
    Returns an empty query.
