We use GitHub as our code hosting platform for version control. When changes get merged into the master branch of the project we need a way to deploy the updates into our lambdas. We use a workaround based in the article https://blog.jakoblind.no/aws-lambda-github-actions/ to do the deployments since lambdas don't have a direct connection to GitHub. We use github actions to deploy the configuration YAML file is under:  `eos-data-lake/.github/workflows/main.yml` 

The store the code of our lambdas under `eos-data-lake/eos-lambda-functions/` when a change is deployed into the master branch only the updated lambda gets deployed automatically in AWS. 

If required new lambdas can be created, we need to add the new lambda in the configuration YAML to add it into the deployment pipeline.
As example we're adding the function `eos-test-lambda`, we add the function under jobs/steps/filter to detect when a change takes place to a determined lambda:

![image](https://user-images.githubusercontent.com/64421257/112698823-28532e80-8e50-11eb-88fd-d97598c444fc.png)

and add the corresponding action to deploy in AWS: 

![image](https://user-images.githubusercontent.com/64421257/112698833-2d17e280-8e50-11eb-81f5-aabd18d067fc.png)

