# Types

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

# Protocols

  - [ArxivRequest](./ArxivRequest):
    A type providing specification of aXiv API request.

# Extensions

  - [URLSession](./URLSession):
    Convenience methods for creating URL data tasks for arXiv requests.

# Global Typealiases

  - [ArxivFetchTaskCompetionHandler](./ArxivFetchTaskCompetionHandler):
    Fetch task completion handler.
  - [ArxivFetchResultKeypath](./ArxivFetchResultKeypath):
    A keypath for storing fetch task results.

# Global Functions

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

# Global Variables

  - [empty](./empty):
    Returns an empty query.
