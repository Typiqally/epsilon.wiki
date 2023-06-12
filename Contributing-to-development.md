## Contributing

So, you're a contributor who wishes to collaborate on one of the most upcoming projects at Fontys ICT and educational innovation. Well, you're at the right place to start your development journey. This guide will walk you through each step in setting up the development environment for Epsilon, and get you up and running as quick as possible.

### Cloning

First step is cloning the repository, which can be done using the following command: `git clone https://github.com/Typiqally/epsilon.git`

### Web API

The Web API serves as the core of Epsilon, handling the retrieval of essential data from Canvas while maintaining a secure connection to safeguard student data. To access the source code of the Web API project, you can navigate to the Epsilon.Host.WebApi directory.

#### Application settings (configuration)

Duplicate the file called `appsettings.example.json` and rename it to `appsettings.json`. Most of the configuration is already done, however some things may need changing, which are named accordingly.

- **Student ID**: Go to the following link: https://fhict.instructure.com/api/v1/users/self, the "id" value is your student ID.
- **Course ID**: Navigate to your personal course in Canvas, the identifier of your personal course can be found in the URL after `/courses/`.
- **Access token**: Go to [https://fhict.instructure.com/profile/settings](https://fhict.instructure.com/profile/settings), navigate to "Approved Integrations" and generate a new access token.

#### Running the back-end

To run the application, execute the following command in the _Epsilon.Host.WebApi_ directory: `dotnet run`. This will startup the Web API and serve a useful Swagger UI, which you can use to explore all of our endpoints: https://localhost:7084/swagger/index.html

### Single-Page Application (SPA)

The Single-Page Application (SPA) plays a crucial role in providing our users with the exceptional user experience they deserve. It serves as the interface for all our styling and client-side code, which is presented directly in the browser. Acting as an interface on the Web API, it ensures seamless usability for our users. To efficiently manage our packages, we utilize [PNPM](https://pnpm.io/) as our preferred package manager. PNPM stands out due to its superior disk efficiency and speed compared to other existing package managers. The source code of the SPA can be found in the Epsilon.Host.Frontend directory.

#### Prerequisites

1. [Node.js](https://nodejs.org/en)
2. [PNPM](https://pnpm.io)

> The easiest way to install PNPM is through the [Corepack](https://pnpm.io/installation#using-corepack), which is shipped together with Node.js

#### Running the SPA

1. Run `pnpm install`, to install the required dependencies
2. Run `pnpm prestart`, to install SSL certificates for development
3. Run `pnpm dev`, to start the project

#### Regenerate API structure

1. Run `pnpm modelGeneration`
2. Make sure the base url is correct for development or production.
