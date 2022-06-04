## Development

### 1. Download

First of all, Download the latest release for your operating system 

[Releases](https://github.com/Typiqally/epsilon/releases)

### 3. Canvas access token

Go to [https://fhict.instructure.com/profile/settings](https://fhict.instructure.com/profile/settings), navigate to "Approved Integrations" and generate a new access token.

![Canvas access token generation](https://i.imgur.com/0ukmuMF.png)

After that, copy the access token and paste it in the `appsettings.json` file, under the `Canvas.AccessToken` setting.

### 4. Personal course ID

First, navigate to your personal course in Canvas. The identifier of your personal course can be found in the URL.
For example, `https://fhict.instructure.com/courses/00001`, in this case `00001` is your personal course identifier.

![Canvas personal identifier URL](https://i.imgur.com/BkjDNtB.png)

Paste this identifier in the `appsettings.json` file, under the `Canvas.CourseId` setting.

### 5. Run the application

To run the application,you need to execute the `Epsilon.Cli.exe` file within a command prompt. 
`.\Epsilon.Cli.exe`

### 6. Export your KPIs

To export your KPIs, you need to execute the `Epsilon.Cli.exe` file within a command prompt. 
`.\Epsilon.Cli.exe --Export:Formats:0 CSV`. At the moment we only support CSV files 

