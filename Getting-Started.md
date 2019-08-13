## Setting up the local development environment
The following instructions assume that you have a few things already set up:
  - git
  - npm
  - Java 8
  - STS (other IDEs should work, but may have different instructions in some places)
  - Maven
  - Angular CLI

### Clone the project repos locally:
  - Install meta (this allows you to run git commands across multiple repos):

    `npm install -g meta`

  - Clone the meta repo (run this command in whatever directory you want the repo to be installed):

    `git clone https://github.com/revaturelabs/caliber-2-meta.git`

  - Clone the sub repos:

    `cd caliber-2-meta`

    `meta git update`

  - Checkout each service into dev branch:
     
     cd into a service

     `git checkout dev`

     `cd ..`

     cd into the next service and repeat

  - Import projects into STS:
    
    - In STS, got to file -> import -> existing maven projects
    - Choose caliber-2-meta as the root directory, then import all projects
    - Import centralized-configurations as "Projects from folder or archive"

### Set up the environment:
  - In STS, attempt to run each of the services as a Spring Boot App. This will fail at this point, but will create run configurations that you will need to edit. You may stop each service as soon as it starts.
  - Create an environment variable SPRING_PROFILES_ACTIVE=dev for each service. This will make each service run under its development configuration. You have a couple of ways of going about this:
    - Set this variable for each service using its run configuration in STS. This is repetitive, but the instructions are the same regardless of the operating system and it will not affect any other Spring Boot apps you may run. To do this:
      - Right click on the project for each service, then go to properties -> Run/Debug Settings and Edit the run configuration
      - Go to the Environment tab and click New, and create a variable with name "SPRING_PROFILES_ACTIVE" and value "dev"
    - Your second option is to set the environment variable globally. This means you only have to set it once, but be aware that it may affect other Spring Boot projects running now or that you may run in the future.
      - To do this on Windows, find "Edit the system environment variables" by searching the start menu
      - Click on "Environment Variables" then create a new variable with name "SPRING_PROFILES_ACTIVE" and value "dev"
  - The config server will need an environment variable telling it where to locate the centralized-configurations repository.
    - Find the centralized-configurations in the meta repo, and copy the path
    - In STS, right click on ConfigServer and go to properties -> Run/Debug Settings -> Edit
    - Go to the environment tab and create and environment variable named "DEV_CENTRAL_CONFIG_REPO" and set the value to the path of the centralized configurations repo.

### Run the services:
  - Restart Eclipse, or STS: If you set up windows, or OS environment variables, you need to restart your IDE for the program to have access to the OS environment variables.
  - In STS, all of the services must be run as a Spring Boot App
  - Some services are dependent on other services and must be run in a particular order:
    - First, run CaliberEureka
    - Second, run ConfigServer
    - Third, run CaliberZuul
    - Now you may start the rest of the services in any order, including all at once.

### Running the Angular front end
  - In a command line, navigate to the frontend directory of caliber-2-meta
  - Install the dependencies:
    
    `npm install`

  - run the Angular development server

    `ng serve -o`

  - This should have opened a new tab in your browser that is running the application. By default this will run on localhost:4200

### Notes
  - If the home page and/or the reports page does not work, in Angular run :


     `npm install ng2-charts@2.2.3 --save` and `npm install chart.js --save`


- services may require some time to work as intended based on the specifications of your computer.