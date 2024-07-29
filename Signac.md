
Signac is a powerful workflow manager, designed to assist researchers and data scientists in managing, organizing, and scaling their data-centric projects. It offers a structured approach to handle large volumes of heterogeneous data, facilitating data reuse, sharing, and reproducibility.

Structured Storage: Signac provides a well-defined indexable storage layout for data and metadata, enabling organized and efficient data management.

Easy Setup: Projects can be initialized via the command line or within Python, creating a directory structure that includes a configuration file and a workspace directory for data storage.

Job-Based Data Model: Data within a project is divided into "jobs," each represented by a directory that contains all associated data and metadata. Each job is uniquely addressable by its state point, ensuring organized data storage​ 

Signac-Flow: This tool extends the Signac framework to manage complex workflows, including defining data pipelines, executing data space operations, and submitting tasks to high-performance computing resources. It supports the development of scalable computational workflows​ ([GitHub](https://github.com/glotzerlab/signac-flow))​.


Efficient Data Access: Users can search and access data either within Python or via the command line, making it convenient to retrieve and manipulate project data.

Query and Grouping Capabilities: The framework allows filtering and grouping of data based on various criteria, aiding in the aggregated analysis of multiple jobs and state points​.

Signac webpage: <https://signac.io/> Documentation:
<https://docs.signac.io/en/latest/>
https://github.com/glotzerlab/signac


# Install signac  

You will need hoomd and numpy to be already installed.

```python
conda install signac signac-flow -c conda-forge
```

The versions on Antonia's campus cluster are signacv2.2.0 and signac-flowv0.28.0

# Simple tutorial  

First, we need to create the project in its own folder

```bash
mkdir my_test_project 
cd my_test_project/ 
signac init MyTestProject
``` 

It should say *Initialized project \'MyTestProject\'* and should have
created a folder called *workspace* and a file called *signac.rc* in
your folder \'my_test_project\'. Right now, the project is blank/empty
and we need to fill/initialize it.

To initialize it, set up your *init.py* file. Project flow and logic is
set up in *project.py*.
