The heart of the BaltCoGo application runs of a `.json` data file. The following guide covers how to maintain this file.

## Environment

There are two different environments for BaltCoGo, `dev` and `prod`. The `dev` file contains Ids that correspond to Citysourced Staging environment and the Accela Dev environment. The production files point to both Citysourced prod and Accela Production.

Need to add something here about the different ids and environment.

**Links**
- [dev]()
- [prod]()

## Process
When updating the files you should follow this exact process to ensure we always have a working file, regardless of the environment.

1. Grab a copy of the `dev` file
1. Change the file to match your needs
1. Upload the file to dev and test
1. Once you are happy, submit a pull request through github to save your changes
1. Grab a copy of the 
