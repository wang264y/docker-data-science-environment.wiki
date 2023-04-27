# Context 

This project is a simplified version of the main branch project of a Dockerized environment. Specifically, this project provides a starting template of a Dockerized environment for R users, which can be extended. This project is completed by Susan Wang, an undergraduate student of the Class of 2023 from Mount Holyoke College, as a Portfolio project. For more information or a Docker contain with Python, R and Julia, please refer to the [MHC docker-data-science-environment repository](https://github.com/mtholyoke/docker-data-science-environment). 

# Project Details 

This repository consists of two branches: the `main` branch includes a version of the Docker container with R using `rocker-verse 4.2.2` image; the `r-with-jupyter` branch includes a version of the Docker container with R using `jupyter/r-notebook:2023-04-10` image. The `rocker-verse 4.2.2` container was built to run R code on R-studio. However, due to constraints and incompatibility of the Macbook arm64, I wasn't successful in bringing up the R-studio. The `jupyter/r-notebook:2023-04-10` was built to run on JupyterLab, which contains the Python module by default.  

To learn more about Susan's other research and project, refer to her [personal website](https://wang264y.github.io/).