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
  - [ArxivQuery.Field.Value](./ArxivQuery_Field_Value)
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
    A namespace for Subject constants.
  - [ArxivSubjects.OtherPhysicsSubjects](./ArxivSubjects_OtherPhysicsSubjects)
  - [ArxivSubjects.CondensedMatter](./ArxivSubjects_CondensedMatter)
  - [ArxivSubjects.Economy](./ArxivSubjects_Economy)
  - [ArxivSubjects.Statistics](./ArxivSubjects_Statistics)
  - [ArxivSubjects.ComputerScience](./ArxivSubjects_ComputerScience)
  - [ArxivSubjects.Astrophysics](./ArxivSubjects_Astrophysics)
  - [ArxivSubjects.ElectricalEngineeringAndSystemsScience](./ArxivSubjects_ElectricalEngineeringAndSystemsScience)
  - [ArxivSubjects.QuantitativeBiology](./ArxivSubjects_QuantitativeBiology)
  - [ArxivSubjects.Mathematics](./ArxivSubjects_Mathematics)
  - [ArxivSubjects.QuantitativeFinance](./ArxivSubjects_QuantitativeFinance)
  - [ArxivSubjects.Physics](./ArxivSubjects_Physics)
  - [ArxivSubjects.NonlinearSciences](./ArxivSubjects_NonlinearSciences)
  - [Utilities](./Utilities):
    Utilites used for library development and debugging.
