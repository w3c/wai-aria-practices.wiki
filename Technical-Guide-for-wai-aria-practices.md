# Links
* Original APG spec-style website (currently "moved" but may return later)
* > https://www.w3.org/TR/wai-aria-practices-1.2/
* Repo for the Bocoup-redesigned website
* > https://github.com/w3c/wai-aria-practices
* Repo for the APG
* > https://github.com/w3c/aria-practices/
* Staging (Automatically built by Netlify when main is updated)
* > https://wai-aria-practices2.netlify.app/aria/apg/

# About Submodules
* Aria-practices is a submodule of wai-aria-practices
* Wai-aria-practices is a submodule of the larger WAI site
* "data" is a submodule of wai-aria-practices which is required by WAI

# About the pipeline
* Content is authored in the aria-practices repo
* ReSpec: The content is converted into a spec-style document by ReSpec
* Prebuild Script: In the wai-aria-practices repo, the ReSpec document is transformed by the prebuild script
> These folders are emptied / deleted whenever the prebuild script runs and then repopulated:
- content
- ARIA/apg/example-index
- content-images/wai-aria-practices/generated
>There are other folders with CSS and other assets:
- _includes
- _plugins
- content-assets
- content-images
* Jekyll build: In the wai-aria-practices repo, after the prebuild script has been run, Jekyll will build the site. When deploying to production, Jekyll build will be run by a WAI system.

## Pipeline overview
<img width="707" alt="Diagram" src="https://user-images.githubusercontent.com/2789098/172406136-4339710a-b18d-4d75-929e-0bf313f73228.png">

