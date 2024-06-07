###### Signac: A workflow manager {#signac_a_workflow_manager}

Signac webpage: <https://signac.io/> Documentation:
<https://docs.signac.io/en/latest/>

##### Install signac {#install_signac}

You will need hoomd and numpy to be already installed.
`conda install signac signac-flow`

##### Simple tutorial {#simple_tutorial}

First, we need to create the project in its own folder
`mkdir my_test_project cd my_test_project/ signac init MyTestProject` It
should say *Initialized project \'MyTestProject\'* and should have
created a folder called *workspace* and a file called *signac.rc* in
your folder \'my_test_project\'. Right now, the project is blank/empty
and we need to fill/initialize it.

To initialize it, set up your *init.py* file. Project flow and logic is
set up in *project.py*.
