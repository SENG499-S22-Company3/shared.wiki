# Overview

This page outlines a proposed workflow for how company 3 sub-teams will integrate their features and achieve end-to-end behavior in our production environments

# Heroku App URLs

_Insert Heroku URLs here for each subteam_

Front-end:
Back-end:
Algorithm 1:
Algorithm 2:

# Proposed Workflow

1. The D&I team aligns on a feature which must be integrated within company 3. 
2. D&I creates a task on ZenHub, for that feature, specifically for the purpose of integration
3. Each D&I member goes back to their respective sub team and outlines what we agreed upon, and if there are any concerns then we can change up the feature's requirements
4. **Create E2E tests in the shared repo for that feature, and confirm with company 4 if that works for them.**
5. **Sub-teams finalize work on that specific feature, and communicate with each other as necessary to make sure their API calls work.**
6. **Before merging work, each subteam test locally to make sure that your solution works with the current architecture/codebase**
7. After merging, check to see if the new integration tests pass, and if not, refactor as necessary such that tests are correct and pass.

This workflow will likely change as we do more integrations and find a faster way to show end-to-end features.