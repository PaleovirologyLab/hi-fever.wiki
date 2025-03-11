While we try to make HI-FEVER compatible across machines and operating systems, inevitably there are always some issues. We will add common issues below as they arise and our recommended solutions:

## **Issues with environment setup on conda**

If you encounter difficulties in resolving the environment from the environment.yml file, for example error messages like:

` LibMambaUnsatisfiableError: Encountered problems while solving. `

` UnsatisfiableError: The following specifications were found to be incompatible with each other. `

` The following packages are incompatible. `

it may be due to the conda setup or version.

As a first solution, set your conda channel_priority to flexible using ` conda config --set channel_priority flexible ` to give the environment solver more flexibility when installing dependencies. Further details on this solution can be found in [Issue 26](https://github.com/PaleovirologyLab/hi-fever/issues/26).



