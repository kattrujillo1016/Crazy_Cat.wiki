For more info (https://sonarcloud.io/documentation/getting-started/github/)( source information) 
# Getting started with GitHub
      ## Signing in to SonarCloud - There is no such thing as a "SonarCloud-only" account. Your SonarCloud account is always tied to a repository service 
         account.
      ## Once you have successfully logged in you will see the SonarCloud welcome screen. Click on Import projects from GitHub.
                ![](https://sonarcloud.io/images/embed-doc/images/getting-started-github-welcome.png)
      ## Set up your organization
          ### Connect your GitHub organization with SonarCloud - When prompted, install the SonarCloud application on GitHub. 
              # This step allows SonarCloud to access your GitHub organization or personal account. 
              # You can select specific repositories to be connected to SonarCloud or just select all. 
              # You can always change this setting later.
          ### Create your SonarCloud organization - SonarCloud is set up to mirror the way that code is organized in GitHub (and other repository 
               providers):
              # Each SonarCloud project corresponds one-to-one with a Github project, which resides in its own Git repository.
              # GitHub projects are grouped into GitHub organizations or personal accounts.
              # Each SonarCloud organization corresponds one-to-one with a GitHub organization or personal account.
              # In this step, you will set up the SonarCloud organization that corresponds to your GitHub organization or personal account.
              # SonarCloud will suggest a key for your SonarCloud organization. This is a name unique across all organizations within SonarCloud. 
              # You can accept the suggestion or change it manually. 
              # The interface will prevent you from changing it to an already existing key.
          ### Choose a plan - Once you have chosen a plan and clicked Create Organization your SonarCloud organization is created!
   ## Set up your analysis
          ### Import repositories 
              # The next step is to import the projects (that is, individual Git repositories) that you want to analyze from your 
              # GitHub organization into your newly created SonarCloud organization, creating a corresponding SonarCloud project for each.
              # SonarCloud will present a list of the repositories in your GitHub organization or personal account. 
              # Select those that you want to import and analyze and click Set Up.
![](https://sonarcloud.io/images/embed-doc/images/getting-started-github-import.png)
         ### Analysis methods  
              # For GitHub repositories, there are two analysis methods available: Automatic analysis and CI-based analysis.
              # SonarCloud will first check your imported repository to see if it qualifies for automatic analysis. 
               If it does, then the analysis will start automatically and the results will appear shortly. 
               Otherwise, proceed with CI-based analysis.
   ## See your analysis results 
              # Once your analysis is complete, SonarCloud will display your analysis results.
       https://sonarcloud.io/images/embed-doc/images/getting-started-results.png
![](https://sonarcloud.io/images/embed-doc/images/getting-started-results.png)