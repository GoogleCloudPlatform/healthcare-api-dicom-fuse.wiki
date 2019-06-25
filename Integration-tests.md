# How to run
Input following parameters in the terminal in project folder:
* If you want to run [locally](https://cloud.google.com/cloud-build/docs/build-debug-locally):

  ```shell
  cloud-build-local --dryrun=false .
  ```

* If you want to run [in the cloud](https://cloud.google.com/cloud-build/docs/running-builds/start-build-manually):

  ```shell
  gcloud builds submit .
  ```
You can use --substitutions=_PARAMETER=custom_parameter to change default parameters in cloudbuild.yaml.
