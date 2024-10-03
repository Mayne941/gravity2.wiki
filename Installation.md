# Installation instructions:
This guide is tested on Windows Subsystems Linux 22.04, Ubuntu 22.04 LTS and Ubuntu Server 22.04 LTS. We anticipate that variations in operating system and system architecture (in particular, servers) will necessitate amendments to the process outlined below, hence this guide is advisory only. Always check the terminal output. This guide is not a substite for computing expertise, consequently users who don't understand the installation instructions should defer to their system administrator's guidance.

1. Ensure you have Conda installed: https://conda.io/projects/conda/en/latest/user-guide/install/index.html
1. Create a new Conda environment called `gravity` with python 3.10: ```conda create -n gravity python=3.10```
1. Activate your Conda environment: ```conda activate gravity```
1. Navigate to directory: ```cd {path-to-dir}```
1. Install command line tool requirements: ```bash install-reqs-local.sh```
1. Install Python libraries with pip: ```pip install -r requirements.txt```
1. (Bash only) ```$ echo "alias gravity='conda activate gravity && uvicorn app.api:app --reload --port 8000'" >> ~/.bashrc```, then refresh your terminal with ```$ source ~/.bashrc```.
1. Check that installation of libraries and third party tools was successful. Activate your GRAViTy-V2 Conda environment with ```$ conda activate gravity```, then call the dependency test with ```$ python3 -m app.test.dep_test```. Check the terminal output for success/error messages.
1. Trigger an example run using the dataset included in the repository (in ./data/eval/). ```$ python3 -m app.test.example_run```. Check the terminal output for success/error messages. Output will be saved to ./output/GRAViTyV2_example_run.