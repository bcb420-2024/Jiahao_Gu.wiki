## 01-A: Install and set up Docker
Estimated duration: 1 hour
Start: 2024/01/09 14:00
End:

### Goals
* Install Docker and create image

### Results
1. Docker was installed successfully
2. Image was pulled from `risserlin/bcb420-base-image:latest` (should be winter2024 version)
3. Container can be run using the command `docker run -e PASSWORD=[REDACTED] -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024`

### Conclusion/Next Steps
Verify the list of packages in the image against the winter2024 version

***
## 01-B: 
Estimated duration: 1 hour
Start: 
End:
