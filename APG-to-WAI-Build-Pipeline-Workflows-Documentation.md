# Overview

To support the content that exists in [w3c/aria-practices](https://github.com/w3c/aria-practices) to be available at on [ARIA Authoring Practices Guide | APG | WAI | W3C](https://www.w3.org/WAI/ARIA/apg/), it has to be passed through transform functions present in this repository. These transforms are at [/scripts/pre-build-library](https://github.com/w3c/wai-aria-practices/tree/main/scripts/pre-build/library).

Then in coordination with the [WAI](https://www.w3.org/WAI/) team, it can be published as a live resource. Additional details are available in the [WAI Website Manual](https://wai-website-theme.netlify.app/workflow/#pr) on preparing the [w3c/wai-aria-practices](https://github.com/w3c/wai-aria-practices) repository for publication.

## Deploy workflow

Whatever work is present on the `main` branch of this repository is what is considered as "ready for publication" in the context of a WAI website deployment. That work is then used to create a "publication pull request" against the `publication` branch. Additional details are on that are described in the [WAI Website Manual](https://wai-website-theme.netlify.app/workflow/#pr).

To keep the content on this repository's `main` in sync with the changes of the [w3c/aria-practices](https://github.com/w3c/aria-practices) `main` branch, the following is done:

1. A new commit is pushed to [w3c/aria-practices](https://github.com/w3c/aria-practices) `main` branch.
2. [w3c/aria-practices#wai-trigger-deploy.yml](https://github.com/w3c/aria-practices/blob/main/.github/workflows/wai-trigger-deploy.yml) is triggered, which then triggers [w3c/wai-aria-practices#deploy.yml](https://github.com/w3c/wai-aria-practices/blob/main/.github/workflows/deploy.yml).
3. It then pulls the latest updates from [w3c/aria-practices](https://github.com/w3c/aria-practices) `main` branch through using `.gitmodules`.
4. It then builds the project as specified in [`wai-aria-practices#README.md`](https://github.com/w3c/wai-aria-practices?tab=readme-ov-file#local-development) and commits the changes to [w3c/wai-aria-practices](https://github.com/w3c/wai-aria-practices) `main` branch.
5. This should then make the latest changes available at [aria-practices.netlify.app](https://aria-practices.netlify.app) in case it may be beneficial to view before any publication is made to [ARIA Authoring Practices Guide | APG | WAI | W3C](https://www.w3.org/WAI/ARIA/apg/).

![diagram showing how deploys will work between w3c/aria-practices and w3c/wai-aria-practices; a description is provided above](https://user-images.githubusercontent.com/7191577/154283062-180320ee-3ef9-4d0b-a503-fda971bfc819.jpg)