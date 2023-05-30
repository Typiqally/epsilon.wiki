In Epsilon, a "CompetenceComponent," or simply a component, represents an individual entity that encapsulates a specific element from the competence document. Components can include the KPI matrix, competence profile, persona, projects, and reflection.

Each component in the application has its own distinct set of data models and fetching mechanisms. These mechanisms are employed to retrieve the required data and convert it into the corresponding return model and export formats. By functioning independently of other components, this approach establishes a modular and scalable architecture, allowing for effortless extension of components for the competence document and performance dashboard.

This page provides a walkthrough of the process for creating a new CompetenceComponent, enabling you to create your own component.

# Establishing a data model
Components are essentially data models that encapsulate all the necessary information to represent a specific component on the frontend. They require the **[CompetenceComponentName("")]** attribute to your component with the desired name for the component. This is used by the backend for retrieving wished components by name. 

Below are two examples of what data models can contain:
<br>
```csharp
[CompetenceComponentName("competence_profile")]
public record CompetenceProfile(                                                 
   IHboIDomain HboIDomain,                                                       
   IEnumerable<ProfessionalTaskResult> ProfessionalTaskOutcomes,                  
   IEnumerable<ProfessionalSkillResult> ProfessionalSkillOutcomes,              
   IEnumerable<EnrollmentTerm> Terms                                             
);
``` 
_Epsilon.Abstractions\Component\CompetenceProfile.cs_
***

```csharp
[CompetenceComponentName("persona")]
public record PersonaPage(
    string PersonaHtml
);
``` 
_Epsilon.Abstractions\Component\PersonaPage.cs_
***

# Adding Word support
To meet the required export format transformations, your data model needs to implement the **ICompetenceWordComponent** interface with a method that extends a Word document with the corresponding component itself. Here's an example of how the **PersonaPage** data model accomplishes this:

```csharp
[CompetenceComponentName("persona")]
public record PersonaPage(string PersonaHtml) : ICompetenceWordComponent
{
    public void AddToWordDocument(MainDocumentPart mainDocumentPart)
    {
        var personaHtmlBuffer = Encoding.UTF8.GetPreamble().Concat(Encoding.UTF8.GetBytes($"<html>{PersonaHtml}</html>")).ToArray();
        using var personaHtmlStream = new MemoryStream(personaHtmlBuffer);

        var formatImportPart = mainDocumentPart.AddAlternativeFormatImportPart(AlternativeFormatImportPartType.Html);
        formatImportPart.FeedData(personaHtmlStream);

        mainDocumentPart.Document.AppendChild(new Body(
            new AltChunk
            {
                Id = mainDocumentPart.GetIdOfPart(formatImportPart),
            }
        ));
    }
}
``` 
_Epsilon.Abstractions\Component\PersonaPage.cs_
***

# Creating the component fetcher class
To retrieve the necessary data for the component's data model, you need to create a component fetcher class by inheriting the **CompetenceComponentFetcher** class with the specified data model created earlier. Here's an example:

```csharp
public class PersonaPageComponentFetcher : CompetenceComponentFetcher<PersonaPage> { }
```
_Epsilon\Component\PersonaPageComponentFetcher.cs_
***

The fetcher class can now override the **Fetch** method to make use of all the services within Epsilon to retrieve the required data. Here's an example:

```csharp
public class PersonaPageComponentFetcher : CompetenceComponentFetcher<PersonaPage>
{
    private readonly IPageHttpService _pageHttpService;
    private readonly IFileHttpService _fileHttpService;
    private readonly CanvasSettings _canvasSettings;

    public PersonaPageComponentFetcher(
        IPageHttpService pageHttpService,
        IFileHttpService fileHttpService,
        IOptions<CanvasSettings> canvasSettings
    )
    {
        _pageHttpService = pageHttpService;
        _fileHttpService = fileHttpService;
        _canvasSettings = canvasSettings.Value;
    }

    public override async Task<PersonaPage> Fetch()
    {
        var courseId = _canvasSettings.CourseId;
        var personaHtml = await _pageHttpService.GetPageByName(courseId, "front_page");

        var updatedPersonaHtml = await GetPersonaHtmlDocument(personaHtml);

        var personaPage = new PersonaPage(updatedPersonaHtml.Text);

        return personaPage;
    }
}
```