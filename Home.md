Welcome to the FlightBookingPortal wiki!

_**Project Setup**_

1.Install .NET SDK: Download and install the latest [.NET SDK](https://dotnet.microsoft.com/download/dotnet) for ASP.NET Core development.
2.Node.js and npm: Install [Node.js](https://nodejs.org/) and [npm](https://www.npmjs.com/), which are required for Angular development.
3.Angular CLI: Install the Angular CLI globally by running **npm install -g @angular/cli** in your terminal.
4.Install Docker Desktop

**Create Asp.Net Core Backend Project**
dotnet new webapi -n FlightBookingBackend

**Create Angular Front end**
ng new ClientApp --directory ./ClientApp

Add a DockerFile, Start Docker Desktop

**Docker Build**
docker build -t flightbookingbackend .

**Docker run**
docker run -p 5000:5000 -td flightbookingbackend







