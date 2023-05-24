# CompetenceComponent
In Epsilon, a "CompetenceComponent," or simply a component, represents an individual entity that encapsulates a specific element from the competence document. Components can include the KPI matrix, competence profile, persona, projects, and reflection.

Each component in the application has its own distinct set of data models and fetching mechanisms. These mechanisms are employed to retrieve the required data and convert it into the corresponding return model and export formats. By functioning independently of other components, this approach establishes a modular and scalable architecture, allowing for effortless extension of components for the competence document and performance dashboard.

This page provides a walkthrough of the process for creating a new CompetenceComponent, enabling you to create your own component.

## 1. Establishing a data model
Components are essentially data models that encapsulate all the necessary information to represent a specific component. Here are two examples of data models:

<table>
<tr>
<td>CompetenceProfile.cs</td> 
<td>PersonaPage.cs</td>
</tr>
<tr>
<td> 

```csharp
public record CompetenceProfile(                                                 
   IHboIDomain HboIDomain,                                                       
   IEnumerable<ProfessionalTaskResult> ProfessionalTaskOutcomes,                  
   IEnumerable<ProfessionalSkillResult> ProfessionalSkillOutcomes,              
   IEnumerable<EnrollmentTerm> Terms                                             
);
``` 

</td>
<td>

```csharp
public record PersonaPage(
    string PersonaHtml
);
``` 

</td>
</tr>
<tr>
<td>The CompetenceProfile data model includes an **IHboDomain** representing the domain, along with corresponding professional task and skill outcomes based on a term.</td>
<td>The PersonaPage, which only required the html from the course's homepage, only needs the HTML to be able to visually render it on the frontend.</td>
</tr>
</table>

Tip: Ensure that the data model contains all the necessary information for the frontend to render the component as desired.

## 2.