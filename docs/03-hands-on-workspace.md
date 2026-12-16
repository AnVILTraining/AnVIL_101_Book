# Hands-on: Terra Workspace {#workspace}

In this chapter you will get some hands-on experience with AnVIL. You will first **clone a Terra Workspace**, creating your own space where you can organize data and carry out analyses. You will then **explore your Workspace**, learning where your data lives and how Terra is organized.

## Preparation

:::{.warning}

1. If you have not previously done so, please follow the [account setup instructions](#create-account) to **create an AnVIL account**.
2. Make sure that you have access to a **Billing Project**.

    - If you are attending a workshop, make sure your instructor has your Google identity (i.e. email address) that you used to create your AnVIL account, so that they can add you to the workshop Billing Project.
    - If you are working through this content independently, you will need to set one up yourself, or contact whoever is managing billing for your team.

:::


## MAGE Dataset

For this exercise, we will be working with some data from the Multi-ancestry Analysis of Gene Expression (MAGE) dataset. The MAGE dataset contains RNA-seq data representing 26 globally-distributed populations across five continental groups.

<img src="03-hands-on-workspace_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h6f9a593aac11593d_0_0.png" width="80%" style="display: block; margin: auto;" />


MAGE is an open access dataset, so no special permissions are needed to work with the data. We won't dig very deeply into the data today, but if you're curious, you can find out more about the project in the [MAGE paper](https://doi.org/10.1038/s41586-024-07708-2) and the [MAGE GitHub repository](https://github.com/mccoy-lab/MAGE).

To help you get started, we have set up a Workspace containing some of the MAGE data. To keep these exercises quick and cheap, this Workspace only includes a few of the MAGE files.

:::{.notice}

After logging in to Terra, please navigate to https://anvil.terra.bio/#workspaces/anvil-outreach/demos-explore-mage

:::


## Clone Workspace

We have set up the MAGE demo Workspace so that everyone has "read" access, but only the AnVIL Training Team has permission to "write" or "compute". This means

- ✅ You can see the files in this Workspace
- ❌ You **cannot** edit the files or add more files
- ❌ You **cannot** launch an interactive computing environment or run a compute job.

These settings prevent other AnVIL users from overwriting the files or spending down the AnVIL Training Team’s computing budget.

The first thing you will need to do is to **"clone" the Workspace**. This will create your own, private copy of the Workspace where you will be able to edit files and run computation.

:::{.notice}
**Tip**
At this point, it might make things easier to open up a new window in your browser and split your screen. That way, you can follow along with this guide on one side and execute the steps on the other.
:::

To clone the MAGE demo Workspace:

:::{.borrowed_chunk}

1. If you're not already there, open the MAGE demo Workspace by clicking this link: https://anvil.terra.bio/#workspaces/anvil-outreach/demos-explore-mage.
    
1. Clone the workspace by clicking the 3-dot menu button (![teardrop button](https://raw.githubusercontent.com/jhudsl/AnVIL_Template/main/child/child_assets/teardrop_button.png){width=25px}). Select "Clone".

    <img src="03-hands-on-workspace_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h7654b6cf3b3cecb3_0_348.png" alt="Screenshot showing the 3-dot menu button. The button has been clicked revealing the 'clone' option. The Clone option and the 3-dot menu button are highlighted." width="100%" />

1. You will see a popup box appear, asking you to configure your Workspace
    a. Give your Workspace clone a name by adding an underscore ("_") and your name or initials (`demos-explore-mage_MyName`). Workspaces must have unique names, and using your name or initials will help your instructor identify your Workspace if you need help.
    a. Select the Billing Project that your instructor has provided for this workshop (or use your own).
    a. Click "Quick Create Workspace".

    
    <img src="03-hands-on-workspace_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h7654b6cf3b3cecb3_0_522.png" alt="Screenshot showing the 'clone a workspace' popup. The Workspace name, Billing Project, and Quick Create Workspace button have been filled in and highlighted." width="100%" />

1. After a brief wait, you should be dropped into your own copy of the Workspace. You can also find your new Workspace by going to https://anvil.terra.bio/#workspaces, where it will be listed under MY WORKSPACES, or you can navigate to it directly by filling the billing project and name into the url (`https://anvil.terra.bio/#workspaces/YOUR_BILLING_PROJECT/YOUR_WORKSPACE_NAME`).

:::

Congratulations! You are now the **owner** of a shiny new Workspace. Since you are the owner, within your Workspace you can:

- ✅ Add, edit, and delete any files in the Workspace
- ✅ Launch interactive computing environments and compute jobs (funded by the Billing Project that you selected when you cloned the Workspace)
- ✅ Share your private copy of the Workspace with other AnVIL users, and control the permissions they have in your Workspace (by default, you and whoever owns the Billing Project are the only ones with access).

:::{.notice}
If you're attending a live Workshop, now would be a good time to [launch RStudio](#rstudio), so that the environment can start provisioning while you explore your Workspace. This will give you more time with your cloud environment before the workshop ends.

If you're working through the material on your own, it's fine to wait until you get to the RStudio chapter. RStudio generally takes < 5 minutes to launch with its default settings.
:::

## Explore Workspace {#explore-workspace}

Terra Workspaces are the fundamental place for organizing your research on AnVIL Let’s take a few minutes to look around the Workspace and get familiar with how things are organized.

### Dashboard

<img src="03-hands-on-workspace_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h7654b6cf3b3cecb3_0_706.png" alt="Screenshot of the MAGE Workspace Dashboard" width="80%" style="display: block; margin: auto;" />

When you first open a Workspace, you will land on the Dashboard. The Dashboard contains a quick summary of useful information about the Workspace:

- **ABOUT THE WORKSPACE**: Similar to a README file, this is a place where you can record any useful information about the Workspace, either notes to yourself (in a private Workspace) or information for collaborators (in a shared Workspace).
- **WORKSPACE INFORMATION**: Here you can see what permissions you have in the Workspace. 
  - **Reader** means you can open the Workspace and see everything, but can’t do any computations or make any edits.
  - **Writer** means you can run computations, which will charge costs to the Workspace’s Billing Project. Writers can also make edits to the Workspace, such as uploading, modifying, and deleting files.
  - **Owner** is similar to Writer, but also allows you to control who can access the Workspace.
- **CLOUD INFORMATION**: Here you can find details about the cloud resources that are backing your Workspace, such as the Google Cloud Bucket where your data are stored, and the Google Billing Project that funds any analyses you do in this workspace.
This can be useful if you need to access or transfer data to or from your Workspace.
- **OWNERS**: Lists the Workspace owners. This can be useful if you need to know who to contact about configuring access to the Workspace or other Workspace issues.


:::{.reflection}

**Try it yourself!**

- What is the Google Bucket Name for your cloned Workspace?

  - <details> <summary>Hint </summary> Look under CLOUD INFORMATION for the Bucket Name. It should look something like this: `fc-8c4a998b-0e6f-4750-b6de-c2d8a2da9d90` </details>

- Make an edit to your Workspace description.

  - <details> <summary>Hint </summary> Click the pencil icon next to “ABOUT THIS WORKSPACE” </details>

:::


### Data

Under the hood, all data on AnVIL is stored in Google Cloud Buckets with unique identifiers (e.g. `gs://fc-8c4a998b-0e6f-4750-b6de-c2d8a2da9d90/expression.counts.csv`). But these can be annoying to work with. In the **DATA tab**, Terra provides tools to help manage the data associated with your Workspace.

<img src="03-hands-on-workspace_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h7654b6cf3b3cecb3_0_722.png" alt="Screenshot of the MAGE Workspace Data tab. The MAGE data table has been selected." width="80%" style="display: block; margin: auto;" />


**TABLES**

At the top of the left column, you can see the Data Tables. This is where you will usually view and manage the majority of your data. Data Tables help you organize your data by creating structured collections of links to the files in Google Buckets.

<img src="03-hands-on-workspace_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h7654b6cf3b3cecb3_0_715.png" alt="Screenshot of a Terra Data Table." width="80%" style="display: block; margin: auto;" />

Often, a Data Table will be organized with one row per sample. The columns can contain text or numeric values (such as metadata about the sample), or can contain links to files (such as fastq or vcf files). In this example (not from the MAGE demo workspace), there is a `cram` file and a `counts.tsv` file for each sample. These files don't live "in" the Data Table; they live in a Google bucket. The Data Table just links to the files, making it easier to find and organize them.

Data Tables are designed to integrate cleanly with Workflows, which can be configured to read Data Table columns as input, and write their results to new columns in the Data Table. This makes it easy to keep track of which downstream files were generated from which raw data files. For example, you could configure an alignment workflow to read the fastq files from one column and automatically generate a new column with links to the resulting bam files for each sample.

For more information about working with Data Tables, see the Terra documentation on [Managing Data with Tables](https://support.terra.bio/hc/en-us/articles/360025758392-Managing-data-with-tables).


**REFERENCE DATA**

<img src="03-hands-on-workspace_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h7654b6cf3b3cecb3_0_737.png" alt="Screenshot of the MAGE Workspace Data tab. The Reference Table section is highlighted." width="80%" style="display: block; margin: auto;" />


This is a convenient place to import public reference data provided by Terra. The Broad Institute provides reference files for common organisms (including hg38 and T2T human, as well as a few model organisms). If these references are suitable for your research, using the data provided by the Broad Institute means you do not have to do any work to import them into Terra, and you do not have to pay storage costs for them. We have not imported any reference data into the MAGE demo Workspace.

For more information, see the documentation on [Broad Public Reference Data](https://support.terra.bio/hc/en-us/articles/4403695390235-Broad-Public-Reference-Data).


**OTHER DATA**

<img src="03-hands-on-workspace_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h7654b6cf3b3cecb3_0_744.png" alt="Screenshot of the MAGE Workspace Data tab. The Other Data section is highlighted and Workspace data has been selected." width="80%" style="display: block; margin: auto;" />

Here you can store additional data and links to files that don’t fit nicely in your Data Tables. These could be computational tools (scripts, Docker images, config files, etc.) that you use across many samples. Or they could be reference genomes and associated files, if you’re bringing your own. Anything that you want to be easy to find but that doesn’t belong in your Data Tables can be placed here.

In our demo MAGE workspace, we use Workspace Data to store a link to a start-up script for installing conda in a Jupyter cloud environment.


#### Where does your data live?

<img src="03-hands-on-workspace_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h2fb84efbdc71517d_0_0.png" alt="Zoomed-in screenshot of a Terra Data Table with a column that contains links to files. The clipboard icon next to the first filename is highlighted." width="80%" style="display: block; margin: auto;" />

Files from your Workspace are stored in Google buckets. You can find the exact location of a file that's listed in a Data Table by hovering over its name and clicking "Copy to clipboard". This will give you the "Uniform Resource Identifier", (URI) for the file (e.g. `gs://fc-8c4a998b-0e6f-4750-b6de-c2d8a2da9d90/expression.counts.csv`), which you can use to interact with it through the terminal via the `gcloud` command-line tool. The first part of the URI indicates the Google bucket that it lives in (e.g. `fc-8c4a998b-0e6f-4750-b6de-c2d8a2da9d90`).

If you click on the filename, you will see a popup with more information about the file.

<img src="03-hands-on-workspace_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h2fb84efbdc71517d_0_8.png" alt="Screenshot of the File Details popup from Terra. The button labeled 'Download for &lt;$0.01' is highlighted. The textbox containing an example terminal command is also highlighted." width="80%" style="display: block; margin: auto;" />


This popup includes a convenient command for copying the file out of the Google bucket. It also shows the **cost to download or copy the file**, since Google charges "egress" fees for copying files out of a bucket.

:::{.warning}

One important thing to know when cloning a Workspace, is that **the cloned copy of a Workspace does not automatically get its own copy of the files**. Instead, links in a clone’s Data Tables point back to the original Workspace. This is very useful for saving on storage costs, but can occasionally cause some confusion.

- If someone does not have at least "Reader" access to the original Workspace, they won’t be able to access the files, even if they have access to the clone.
- If files are deleted in the original Workspace, they will no longer be available in the clone.

If you want a separate copy of the files, you will need to explicitly copy them over to your Workspace (e.g. through the terminal, using `gcloud storage cp`).
:::

Files which are stored outside the current Workspace are marked with a diamond-shaped information icon in Data Tables.

<img src="03-hands-on-workspace_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h2fb84efbdc71517d_0_15.png" alt="Zoomed-in screenshot of a Terra Data Table with a column that contains links to files. The diamond-shaped info icon next to the first filename is highlighted." width="80%" style="display: block; margin: auto;" />



A useful pattern that takes advantage of this is to create a Workspace for storing primary data, and then carry out analyses in clones of this Workspace. People can be given read-only access to the primary Workspace, and can create clones without incurring storage fees for the primary data. This pattern helps protect the primary data from being accidentally overwritten, and also prevents it from getting cluttered with intermediate results and other analysis artifacts.

:::{.reflection}

**Try it yourself!**

- Which files in the `MAGE` Data Table are in your Workspace’s bucket, and which of them are in the original Workspace?

  - <details> <summary>Answer </summary> All the files in this table belong to the original Workspace. They all have the diamond-shaped information icon next to them. </details>

- What is the URI (including the Google bucket) of the file containing the MAGE sample metadata?

  - <details> <summary>Hint </summary> Open the `MAGE` Data Table, then hover over the file name `sample.metadata.MAGE.v1.0.txt` and click "Copy to clipboard". Paste this anywhere to see the URI. </details>

- Under Workspace Data, what is the command to download the startup script (`install-conda.sh`)?

  - <details> <summary>Hint </summary> Open "Workspace Data", then click on the filename (`install-conda.sh`). You should see a popup with information about the file, including an example command showing you how to download it from a terminal. </details>

:::


### Analyses

Next we have the **Analyses tab**, which gives you easy access to Jupyter Notebooks (`.ipynb`) and R Markdown (`.Rmd`) files.

<img src="03-hands-on-workspace_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h2ec0feb279b2b86_0_0.png" alt="Screenshot of the Analyses tab, which has links to Jupyter Notebook and R Markdown files." width="80%" style="display: block; margin: auto;" />

Similar to Data Tables, the files don’t "live" on this page; they live in your Google bucket, and this page just provides convenient links for easier access. Terra does some work behind the scenes to automate this for you – Notebook files that you create while working in Jupyter or RStudio will automatically show up on this page.

We’ll come back to this page when we launch RStudio.


### Workflows

Finally, we have the **Workflows tab**, along with the **Submission History tab**. Together these two tabs are where you manage batch workflows.

<img src="03-hands-on-workspace_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h2ec0feb279b2b86_0_6.png" alt="Screenshot of the Workflows tab. No Workflows have been added to this Workspace." width="80%" style="display: block; margin: auto;" />

- In the **Workflows tab**, you can import new Workflows (e.g. from Dockstore) and configure and launch Workflow runs.
- In the **Submission History tab** you can check the status of running or completed Workflows, and can find detailed information and logs.

Workflows are beyond the scope of AnVIL 101, but here are some resources for learning more:

- [AnVIL tutorial on WDL Workflows](https://jhudatascience.org/AnVIL_Book_WDL/index.html)
- [Terra documentation on Workflows](https://support.terra.bio/hc/en-us/sections/360004147011)


## Conclusion

Now that you've gotten oriented in your Terra Workspace, it's time to start computing! In the next chapter, you will launch an RStudio cloud environment.








