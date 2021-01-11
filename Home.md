# Types

  - [ArxivEntry](./ArxivEntry):
    `ArxivEntry` is a single parsed `entry` element from arXiv API reponse.
  - [ArxivEntry.Author](./ArxivEntry_Author):
    Encapsulates information about a single autor.
  - [ArxivFetchTask](./ArxivFetchTask):
    A task used for fetching and parsing given `ArxivRequest`.
  - [ArxivParser](./ArxivParser):
    A parser for arXiv API atom feed.
  - [ArxivQuery](./ArxivQuery):
    Defines search criteria for arXiv request.
  - [ArxivQuery.Field](./ArxivQuery_Field):
    `ArxivQuery.Field` is used to restrict term search to specific article field.
  - [ArxivRequest](./ArxivRequest):
    `ArxivRequest` is a full sppecification of an arXiv API request.
  - [ArxivRequest.SortingCriterion](./ArxivRequest_SortingCriterion):
    Defines sorting criteria for  articles returned by API calls.
  - [ArxivRequest.SortingOrder](./ArxivRequest_SortingOrder):
    Defines sorting order for articles returned by API calls.
  - [ArxivRequest.SearchScope](./ArxivRequest_SearchScope):
    Defines scope of the articles to be matched against an `ArxivQuery`.
  - [ArxivResponse](./ArxivResponse):
    `ArxivResponse` is parsed arXiv API reponse.
  - [ArxivSession](./ArxivSession):
    `ArxivSession`enapsulates network communication and keeps track of individual fetch tasks.
  - [ArxivSubject](./ArxivSubject):
    Representation of a single searchable arXiv subject.
  - [SubjectTree](./SubjectTree):
    Recursive tree structure used for grouping of arXive subjects.
  - [ArxivKitError](./ArxivKitError):
    `ArxivKit` error.
  - [ArxivSubjects](./ArxivSubjects):
    Namespace for all Subject constants.
  - [ArxivSubjects.OtherPhysicsSubjects](./ArxivSubjects_OtherPhysicsSubjects):
    Namespace for physics subject that are not classified under Condensed Matter, Astrophysics or Physics.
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
