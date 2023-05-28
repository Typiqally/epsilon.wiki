# CompetenceComponent
In Epsilon, a "CompetenceComponent," or simply a component, represents an individual entity that encapsulates a specific element from the competence document. Components can include the KPI matrix, competence profile, persona, projects, and reflection.

Each component in the application has its own distinct set of data models and fetching mechanisms. These mechanisms are employed to retrieve the required data and convert it into the corresponding return model and export formats. By functioning independently of other components, this approach establishes a modular and scalable architecture, allowing for effortless extension of components for the competence document and performance dashboard.

This page provides a walkthrough of the process for creating a new CompetenceComponent, enabling you to create your own component.

## 1. Establishing a data model
Components are essentially data models that encapsulate all the necessary information to represent a specific component in the frontend. Here are two examples of data models:

### **CompetenceProfile.cs**
```csharp
public record CompetenceProfile(                                                 
   IHboIDomain HboIDomain,                                                       
   IEnumerable<ProfessionalTaskResult> ProfessionalTaskOutcomes,                  
   IEnumerable<ProfessionalSkillResult> ProfessionalSkillOutcomes,              
   IEnumerable<EnrollmentTerm> Terms                                             
);
``` 
The CompetenceProfile data model includes an **IHboDomain** representing the domain, along with corresponding **ProfessionalTask** and **ProfessionalSkill** outcomes based on a term.

### **PersonaPage.cs**
```csharp
public record PersonaPage(
    string PersonaHtml
);
``` 
The PersonaPage data model on the contrary only includes a string, which will represent the HTML of the Persona.

## 2. Make your data model implement the **ICompetenceWordComponent** interface
The data model now needs to implement the **ICompetenceWordComponent** interface so that it meets the required export format transformations. Also do'nt forget to give your component the **[CompetenceComponentName("")]** attribute with the name of your component. Here is an example of how the PersonaPage data model did it:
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

## 3. Creating the component fetcher class
To retrieve the data the component needs to create the data model, the component fetcher class needs to be implemented by inheriting the **CompetenceComponentFetcher** class with specified data model created earlier. An example of this can be found below:

```csharp
public class PersonaPageComponentFetcher : CompetenceComponentFetcher<PersonaPage> { }
```

The fetcher class can now override the Fetchmake use of all the services within Epsilon to retrieve the required data. An example of the override can be found below:

```csharp
public override async Task<PersonaPage> Fetch()
{
    var courseId = _canvasSettings.CourseId;
    var personaHtml = await _pageHttpService.GetPageByName(courseId, "front_page");

    var updatedPersonaHtml = await GetPersonaHtmlDocument(personaHtml);

    var personaPage = new PersonaPage(updatedPersonaHtml.Text);

    return personaPage;
}
```