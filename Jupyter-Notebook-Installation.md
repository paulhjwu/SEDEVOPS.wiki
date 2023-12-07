# **Using virtualenvs:**

## Activate the virtualenv: Open a terminal window and activate the virtualenv that contains the desired Python installation. For example, to activate a virtualenv named venv, use the following command:

<br/>
`Bash
`
`source venv/bin/activate`
<br/>
Use code with caution. [Learn more](https://bard.google.com/faq#coding)
Install ipykernel: Ensure that the ipykernel package is installed in the active virtualenv. If not, install it using the following command:
<br/>
`Bash`
`pip install ipykernel`
<br/>
Use code with caution. [Learn more](https://bard.google.com/faq#coding)
<br/>
## Install the kernel spec: Install the kernel spec for the activated virtualenv using the following command:
<br/>
`Bash`
`python -m ipykernel install --user`
<br/>
Use code with caution. [Learn more](https://bard.google.com/faq#coding)
This will create a kernel spec file in the user's kernelspec directory, which allows Jupyter Notebook to recognize the virtualenv's Python installation as a viable kernel.
<br/>

## After installing the kernel spec, you should be able to select the specific Python environment when starting a Jupyter Notebook. To do this, open Jupyter Notebook and click on the "Kernel" menu. In the "Change kernel" section, you should see the newly installed kernel spec listed. Select the desired kernel spec to start Jupyter Notebook using that specific Python environment.