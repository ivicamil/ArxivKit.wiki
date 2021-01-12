# Types

  - [ArxivEntry](./ArxivEntry):
    A single parsed `entry` element from arXiv API reponse.
  - [ArxivEntry.Author](./ArxivEntry_Author):
    A single parsed `author` element from arXiv API reponse.
  - [ArxivFetchTask](./ArxivFetchTask):
    A task used for fetching and parsing articles specified by `ArxivRequest`.
  - [ArxivParser](./ArxivParser):
    A parser for arXiv API atom feed.
  - [ArxivQuery](./ArxivQuery):
    Specifies search criteria for arXiv request.
  - [ArxivQuery.Field](./ArxivQuery_Field):
    Used to restrict term search to specific article field.
  - [ArxivRequest](./ArxivRequest):
    A full sppecification of an arXiv API request.
  - [ArxivRequest.SortingCriterion](./ArxivRequest_SortingCriterion):
    Specifies sorting criteria for  articles returned by API calls.
  - [ArxivRequest.SortingOrder](./ArxivRequest_SortingOrder):
    Specifies sorting order for articles returned by API calls.
  - [ArxivRequest.SearchScope](./ArxivRequest_SearchScope):
    Defines scope of the articles to be matched against an `ArxivQuery`.
  - [ArxivResponse](./ArxivResponse):
    A parsed arXiv API reponse.
  - [ArxivSession](./ArxivSession):
    Enapsulates network communication and keeps track of individual fetch tasks.
  - [ArxivSubject](./ArxivSubject):
    Representation of a single searchable arXiv subject.
  - [SubjectTree](./SubjectTree):
    Recursive tree structure used for grouping arXiv subjects.
  - [ArxivKitError](./ArxivKitError):
    Defines errors that can be returned from `ArxivKit` APIs.
  - [PastPeriodFromNow](./PastPeriodFromNow):
    Represents a period from point in the past to now, defined in days,weeks, months or years.
  - [PastPeriodFromNow.CalendarUnit](./PastPeriodFromNow_CalendarUnit):
    Calendar components relevant for searching arXiv articles by date.
  - [ArxivSubjects](./ArxivSubjects):
    Namespace for all Subject constants.
  - [ArxivSubjects.OtherPhysicsSubjects](./ArxivSubjects_OtherPhysicsSubjects):
    Namespace for physics subject that are not classified under Physics, Astrophysics, Condensed Matter or Nonlinear Sciences.
  - [ArxivSubjects.CondensedMatter](./ArxivSubjects_CondensedMatter):
    Namespace for Condensed Matter subject constants.
  - [ArxivSubjects.Economy](./ArxivSubjects_Economy):
    Namespace for Economy subject constants.
  - [ArxivSubjects.Statistics](./ArxivSubjects_Statistics):
    Namespace for Statistics subject constants.
  - [ArxivSubjects.ComputerScience](./ArxivSubjects_ComputerScience):
    Namespace for Compute Science subject constants.
  - [ArxivSubjects.Astrophysics](./ArxivSubjects_Astrophysics):
    Namespace for Astrophysics subject constants.
  - [ArxivSubjects.ElectricalEngineeringAndSystemsScience](./ArxivSubjects_ElectricalEngineeringAndSystemsScience):
    Namespace for Electrical Engineering And Systems Science subject constants.
  - [ArxivSubjects.QuantitativeBiology](./ArxivSubjects_QuantitativeBiology):
    Namespace for Quantitative Biology subject constants.
  - [ArxivSubjects.Mathematics](./ArxivSubjects_Mathematics):
    Namespace for Mathematics subject constants.
  - [ArxivSubjects.QuantitativeFinance](./ArxivSubjects_QuantitativeFinance):
    Namespace for Quantitative Finance subject constants.
  - [ArxivSubjects.Physics](./ArxivSubjects_Physics):
    Namespace for Physics subject constants.
  - [ArxivSubjects.NonlinearSciences](./ArxivSubjects_NonlinearSciences):
    Namespace for Physics Nonlinear Sciences constants.
  - [Utilities](./Utilities):
    Utilites used for library development and debugging.
