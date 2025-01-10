Name: Katarina Vucic \
Date: January 10, 2024 \
Estimated Time: 1 hour \
Time Taken: _ hour \
Amount of Time Taken: 9:40AM - 11:00AM, ____ - ____

----

## R and RStudio

I already have an installation of R and RStudio. For this course, I will instead use Docker for its package managing benefits.


## Docker

The section on Docker can be found [here](https://bcb420-2025.github.io/R_basics/r_install.html#docker). 

**Docker**: a platform for running containers, similar to virtual machines. \
**Container**: Self-contained running system, derived from an image. \
**Image**: Blueprint for a container, built from a Dockerfile. \
**Volume**: Persistent data storage outside the container. 

The following command: \
* Maps /Users/risserlin/bcb420_code (host) to /home/rstudio/projects (container). \
* Files saved in /home/rstudio/projects persist on the host system. \

```
docker run -e PASSWORD=changeit --rm \
  -v /Users/risserlin/bcb420_code:/home/rstudio/projects \
  -p 8787:8787 \
  risserlin/bcb420-base-image:winter2025
```

## Setting Up Docker

I already have Docker installed, so I just confirmed my installation matches that of the instructions.

All Docker code will be kept in the `/Users/katarinavucic/Desktop/personal/uni/winter2025/BCB420` directory.

Command for MacOS (I have an M1 chip so I had to switch to the arm64 installation):
```
docker run -e PASSWORD=changeit --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2025-arm64
```

⚠️ My Docker Desktop is refusing to open for some reason, will need to restart my computer to see if that solves the issue.
🛠️ : I am getting an error that Docker is damaged and can't be opened. Upon further investigation, I found that this is a bug with the newest version of docker when looking at [installation options](https://docs.docker.com/desktop/setup/install/mac-install/), bringing me to this [GitHub issue](https://github.com/docker/for-mac/issues/7527) containing a [patch release version](https://docs.docker.com/desktop/cert-revoke-solution/#upgrade-to-docker-desktop-version-4372-recommended). 

The volume is now up and running! 

<img width="743" alt="Screenshot 2025-01-10 at 10 47 14 AM" src="https://github.com/user-attachments/assets/7d70facb-d4fc-412f-95b4-34045c8832ff" />

## Writing Docker Files

I used the Docker Docs documentation for [writing Docker files](https://docs.docker.com/get-started/docker-concepts/building-images/writing-a-dockerfile/) and [building, tagging, and publishing an image](https://docs.docker.com/get-started/docker-concepts/building-images/build-tag-and-publish-an-image/) to guide the creation of my dockerfile.

1. `docker build -t docker-test .`: build docker file with name docker-test.
2. `docker image ls`: list docker images
3. `docker run -e PASSWORD=changeit --rm -v "$(pwd)":/home/rstudio/projects -p 8787:8787 docker-test`: run docker-test image.


