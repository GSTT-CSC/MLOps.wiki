### Publishing a Release

Publishing a release is a mostly automated process that only requires three steps:

1. Update the version number in [_version.py](https://github.com/GSTT-CSC/MLOps/blob/main/mlops/_version.py) to reflect the new python package version. It is recommended that this remains in lockstep with the release numbering.

2. The details of the information uploaded to PyPI are populated from [setup.cfg](https://github.com/GSTT-CSC/MLOps/blob/main/setup.cfg) - update the relevant fields of this file such as descriptions, python versions, and requirements for the new release.

3. Create the new release. From the [main page](https://github.com/GSTT-CSC/MLOps), press the release link on the right hand side of the page, then proceed with the _draft a new release_ button. 

Step 3 triggers a GitHub action [Upload Python Package](https://github.com/GSTT-CSC/MLOps/actions/workflows/python-publish.yml) that performs the release, and result in an updated version of the package on PyPI.

### Updating MLflow Version

The version of MLflow that is used will need to be updated when necessary, it is important that the following steps are completed to ensure that the version is consistent across all our processes.

* The version of MLflow used by the mlflow_server is determined in this [requirements file](https://github.com/GSTT-CSC/MLOps/blob/main/mlflow_server/mlflow/requirements_mlflow.txt). This will need to be updated. Following making the change, any current mlflow_server instances (for example on the headnode or locally) will need to be brought down and then rebuilt using the updated version.

* The version of MLflow should also be updated in the main [requirements.txt](https://github.com/GSTT-CSC/MLOps/blob/main/requirements.txt) file for consistency.

* Additionally, the MLflow version used by the csc-mlops python package will need to be updated. This can be updated in [setup.cfg](https://github.com/GSTT-CSC/MLOps/blob/main/setup.cfg), and then the release process can be followed. Ensure that following these changes your code is using the latest version of the csc-mlops package.