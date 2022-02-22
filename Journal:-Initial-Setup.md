# Overview
The objective of the initial course journal was to set up a repository inside BCB420 and download Docker, a software platform that can help with optimizing the workflow for Bioinformaticians.

Started: January 08, 2022
Completion Date: January 14, 2022

Estimated time: 2 hours

Total time spent: 1.5 hours

# Progress
* Requested entry to BCB420 Github organization by sending an [issue](https://github.com/bcb420-2022/Student_Wiki/issues/7). Accepted the invitation.
* Created the homepage and Initial Journal setup page under bcb420-22/Anna_Lai.
* Downloaded [Docker](https://www.docker.com/products/docker-desktop) on Windows.
* Ran the command `docker run -e PASSWORD=mypassword --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2022` on Windows Powershell. `mypassword` was replaced with a string of my own choice. Got an expected warning `Unable to find image 'risserlin/bcb420-base-image:winter2022' locally` as in the instructions and completed the setup.

![](https://github.com/bcb420-2022/Anna_Lai/blob/main/Initial_setup2.png)

* Navigated to Google Chrome and typed in `localhost:8787`. An instance of R studio was there. Alternatively, click open in browser in Docker.

![](https://github.com/bcb420-2022/Anna_Lai/blob/main/open_in_browser_docker.png)

* Downloaded the GitHub repository locally for easier file management.

# Outcomes
* Setup BCB420 course repository (this repository) with a mini introduction on the wiki page.
* Initiated R Studio managed by Docker for future use.

![](https://github.com/bcb420-2022/Anna_Lai/blob/main/RStudio_docker.png)

# Outlook
* Will familiarize myself furthermore with Docker by experimenting with containers and images.
* Try to download some packages in the R hosted by Docker.

# References
How to set up the journal and what to document: https://bcb420-2022.github.io/General_course_prep/journal.html#estimate-duration

Docker documentation in BCB420 wiki for Windows: https://bcb420-2021.github.io/R_basics/r-install.html#r_docker

Docker documentation: https://docs.docker.com/get-started/
