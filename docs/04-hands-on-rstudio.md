# Hands-on: RStudio {#rstudio}



In this chapter, you will learn how to work with RStudio cloud computing environments on AnVIL. You will **launch an RStudio cloud environment** and learn how to **access files in cloud environments**. You will also learn how to **pause or delete your cloud environment** to reduce costs, and how to **monitor your existing cloud environments**.


## Preparation

:::{.warning}

This chapter assumes you have already cloned the MAGE demo Workspace. If you have not done so, follow the instructions in [Hands-on: Terra Workspace](#workspace) to get your Workspace set up. You cannot run RStudio on AnVIL without a Workspace.

:::


## Launch RStudio

First we need to create a new cloud environment. From your cloned copy of the `demos-explore-mage` Workspace:

:::{.borrowed_chunk}

    



1. Within your Workspace, click on the cloud icon on the far right to access your Cloud Environment options.  If you don’t see this icon, you may need to scroll to the right.

    <img src="04-hands-on-rstudio_files/figure-html//1a35Mb8f0M-bQkBcHa1cyQc6YxXoBLtExCz96nv08vkA_g14ea2db115d_0_22.png" alt="Screenshot of a Terra Workspace. The cloud icon to create a new cloud environment is highlighted." width="100%" />

1. In the dialogue box, click the "Settings" button under RStudio.

    <img src="04-hands-on-rstudio_files/figure-html//1a35Mb8f0M-bQkBcHa1cyQc6YxXoBLtExCz96nv08vkA_g14ea2db115d_0_18.png" alt="Screenshot of the Cloud Environment Details dialogue box. The Settings button under RStudio is highlighted." width="100%" />

1. You will see some configuration options for the RStudio cloud environment, and a list of costs because it costs a small amount of money to use cloud computing.

    <img src="04-hands-on-rstudio_files/figure-html//1a35Mb8f0M-bQkBcHa1cyQc6YxXoBLtExCz96nv08vkA_g256428d32e5_0_10.png" alt="Screenshot of the RStudio Cloud Environment dialogue box. The cost to run the environment is highlighted." width="100%" />



1. Configure any settings you need for your cloud environment.  If you are uncertain about what you need, the default configuration is a reasonable, cost-conservative choice.  It is fairly easy to increase your compute resources later, if needed, but harder to scale down. Scroll down and click the "CREATE" button when you are satisfied with your setup.

    <img src="04-hands-on-rstudio_files/figure-html//1a35Mb8f0M-bQkBcHa1cyQc6YxXoBLtExCz96nv08vkA_g256428d32e5_0_16.png" alt="Screenshot of the RStudio Cloud Environment dialogue box. The 'CREATE' button is highlighted." width="100%" />

    

    

    

    

    

    

1. The dialogue box will close and you will be returned to your Workspace.  You can see the status of your cloud environment by hovering over the RStudio icon.  It will take a few minutes for Terra to request computers and install software.

    <img src="04-hands-on-rstudio_files/figure-html//1a35Mb8f0M-bQkBcHa1cyQc6YxXoBLtExCz96nv08vkA_g14ea2db115d_0_91.png" alt="Screenshot of a Terra Workspace. The hovertext for the RStudio icon is highlighted, and indicates that the status of the environment is 'Creating'." width="100%" />

1. When your environment is ready, its status will change to "Running".  Click on the RStudio logo to open a new dialogue box that will let you launch RStudio.

    <img src="04-hands-on-rstudio_files/figure-html//1a35Mb8f0M-bQkBcHa1cyQc6YxXoBLtExCz96nv08vkA_g14ea2db115d_0_95.png" alt="Screenshot of a Terra Workspace. The hovertext for the RStudio icon is highlighted, and indicates that the status of the environment is 'Running'." width="100%" />
    
1. Click the launch icon to open RStudio.  This is also where you can pause, modify, or delete your environment when needed.

    <img src="04-hands-on-rstudio_files/figure-html//1a35Mb8f0M-bQkBcHa1cyQc6YxXoBLtExCz96nv08vkA_g14ea2db115d_0_99.png" alt="Screenshot of the RStudio Environment Details dialogue box. The 'Open' button is highlighted." width="100%" />

1. You should now see the RStudio interface with information about the version printed to the console.

    <img src="04-hands-on-rstudio_files/figure-html//1a35Mb8f0M-bQkBcHa1cyQc6YxXoBLtExCz96nv08vkA_g14ea2db115d_0_103.png" alt="Screenshot of the RStudio environment interface." width="100%" />

:::{.dictionary}
For more information about configuring your RStudio environment, you can check the Terra docs:

- [Starting and customizing your RStudio app](https://support.terra.bio/hc/en-us/articles/360058138632-Starting-and-customizing-your-RStudio-app)
- [What packages are installed on preconfigured Cloud Environments?](https://support.terra.bio/hc/en-us/articles/360060989111-What-packages-are-installed-on-preconfigured-Cloud-Environments)
- [Preconfigure a Cloud Environment with a startup script](https://support.terra.bio/hc/en-us/articles/360058193872-Preconfigure-a-Cloud-Environment-with-a-startup-script)
- [Cloud Environment FAQs](https://support.terra.bio/hc/en-us/articles/360057425291-Cloud-Environment-FAQs)
:::
:::

This process takes a few minutes – usually <5 minutes if you use the RStudio or Jupyter images provided by Terra, or ~10 minutes for Galaxy. Custom images can take longer, depending on how long it takes to install the tools. Behind the scenes, Terra is:

1. Requesting the necessary compute resources from Google Cloud Platform (e.g. CPUs/GPUs, RAM, hard drive space)
2. Installing and configuring the tools you selected (RStudio, Jupyter or Galaxy)

The preconfigured RStudio environments provided by Terra come with some useful tools, including Bioconductor. You can install additional tools and packages using a [custom startup script](https://support.terra.bio/hc/en-us/articles/360058193872-Preconfigure-a-Cloud-Environment-with-a-startup-script) (easy), or by creating your own [Docker image compatible with Terra](https://support.terra.bio/hc/en-us/articles/360037143432-Docker-tutorial-Custom-Cloud-Environments-for-Jupyter-Notebooks) (harder).


:::{.notice}

If you’re attending a live Workshop, you can go back to the [Explore Terra Workspace](#explore-workspace) while you wait.

If you have already completed *Explore Terra Workspace*, you can check out some of the resources listed above for more in-depth documentation about working with cloud environments on Terra.

:::


## Manage Data with `AnVILGCP`

Now you’ve got a cloud environment complete with software, but it does not yet hold any data.

Data on AnVIL are stored in Google Cloud Platform **storage buckets**. In order to work with your data in RStudio, you will need to copy them to the **persistent disk** attached to your cloud environment. Your persistent disk is like the hard drive for your cloud environment - any files you work with in RStudio are stored on your persistent disk.

Terra does not automatically copy the data from your Workspace to your cloud environment; you will need to manually copy over the files you need. This helps control costs by reducing the size of the persistent disk – it only needs to be big enough to hold the files you are actively working with, not all files in your Workspace. By default Terra uses a 50 GB persistent disk, though you can adjust this if needed.

When working in RStudio, there are two ways to copy files from your Workspace to your persistent disk:

1. Use the [`AnVILGCP`](https://bioconductor.org/packages/AnVILGCP) R package. This package is maintained by the AnVIL team, and provides commands for interacting with Terra Workspaces.
    a. The commands for working with Terra Data Tables can be especially useful. For example, you could filter your samples based on some field(s) in a Data Table, and then copy the data files for just this subset of samples to your persistent disk for further analysis.
2. Use the `gcloud storage` command-line interface in the Terminal. This works fine for moving files around, but is not aware of Terra-specific features, such as Data Tables. `gcloud storage` only sees the bucket, not the rest of your Workspace.

In today’s exercise, you will use the `AnVILGCP` package to transfer MAGE data files to your persistent disk.


::: {.borrowed_chunk}

1. In the file browser in RStudio, click on `PCA.Rmd`. This file contains all the code we’ll be using for this exercise.
1. Uncomment the first line of the first code block (`# BiocManager::install( "AnVILGCP" )`) by deleting the `#`. Then click the play button for the code block to run the code.
    a. This will install the `AnVILGCP` package, and load it into your R environment.
    a. After that package has successfully installed, comment the line back out (add back the `#`) so that you don’t reinstall the package every time you run the Notebook.
1. Run the next codeblock to import a Data Table.
    a. `mage <- avtable( "MAGE" )` imports the Data Table named “MAGE” from the current Workspace into your R environment as a dataframe named `mage`.
    a. `mage` prints out the contents of the Data Table.
1. Run the next codeblock to transfer two files from the GCP bucket to your persistent disk.
    a. `gcloud_storage( paste( "cp", mage[1,2], "." ) )` copies the file listed in row 1, column 2 of the `mage` dataframe to the current directory of your persistent disk.
    a. `gcloud_storage( paste( "cp", mage[2,2], "." ) )` likewise copies the file from row 2, column 2.
    a. There are more sophisticated ways we could use to select which files to copy, but this will suffice for today’s exercise. You can read the [AnVILGCP documentation] for more details on how to work with `AnVILGCP`.
1. The remaining codeblocks use the MAGE data to create a PCA plot. Go ahead and run these codeblocks to make sure you were able to successfully transfer the data to your persistent disk. You should not need to edit any of these codeblocks, just make sure to run them in order.
    a. If you have any trouble, ask for help! Talk to your instructor/TAs in a live workshop, or post on [help.anvilproject.org](http://help.anvilproject.org) if you’re working through the material on your own.

:::

:::{.warning}

Two important things to know about your persistent disk:

1. **It is completely private to you** and cannot be shared. Any files you wish to share must be transferred off of the persistent disk (e.g. to the Workspace bucket).
1. **It is not backed up**. Persistent disks are usually pretty stable, but they are not backed up and are not suitable for long-term storage. Any files you wish to preserve long-term should be transferred to the Workspace bucket.

:::


## Managing Notebooks

One thing to be aware of when working with `.Rmd` files is that Notebooks (`.Rmd` or `.ipnyb` files) get special treatment in Terra.

When you create a Notebook file on your RStudio persistent disk, Terra (1) **automatically backs it up to your Workspace storage bucket**, and (2) **creates a link to it in the Analysis Tab** of your Workspace. This prevents Notebooks from being lost when a persistent disk is deleted, and helps facilitate collaboration within a Workspace. Because persistent disks are private, collaborators cannot see any work you’re doing within RStudio. Automatically copying your Notebooks to the bucket ensures other Workspace members always see the most up-to-date versions of any Notebook-based analyses. When you create a new RStudio environment, `.Rmd` files are automatically copied from the bucket to your persistent disk.

<img src="04-hands-on-rstudio_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h3034fc2deba2decc_0_0.png" alt="Screenshot of the Terra Workspace Analyses tab. The PCA.Rmd file is highlighted." width="80%" style="display: block; margin: auto;" />

Terra also **protects Notebooks from conflicting edits, by “locking” Notebook files when they are in use**. If one member of the Workspace is editing a Notebook file, other members cannot edit the file until the first member is done with it.

Additionally, unlike files in Data Tables, when you clone a Workspace, **your cloned Workspace gets a private copy of any Notebook files**. This means you can freely edit the Notebooks in your copy of the Workspace without affecting the Notebooks in the original Workspace.


## Shutdown RStudio

When you’re done working in RStudio, it’s important to **shut it down so that you don’t continue accruing costs**. The following section walks you through pausing and deleting your RStudio environment.

:::{.warning}

If you are attending AnVIL101 workshop, **please [Delete RStudio](#delete_rstudio) when you are done exploring your cloud environment**.

If you did not get a chance to finish the exercises, you may [Pause RStudio](#pause_rstudio) and resume them on your own later. We generally leave the workshop Billing Project active for a couple of days to give attendees a chance to finish up anything that they didn’t get to during the workshop. After a couple of days, we will close out the Billing Project and your Workspace and cloud environment will no longer be available. To continue working at that point, you will need your own Billing Project.

:::

### Pausing vs. Deleting


Cloud computing costs are based on the amount of time you use the computing resources, so it's important to clean up after yourself when you're done, and not just leave the computers running.

There are two ways to "shut down" your cloud environment on AnVIL:

- **Pause** the environment: This will save a copy of your work, and then release the computers for other people to use them.  **Do this if you plan to continue working in your cloud environment**.
    - It's similar to turning off your computer or phone - when you start it back up, everything will be where you left it.
    - This still costs a small amount of money, but much less than leaving the computer running.  
- **Delete** the environment: This will delete everything and then release the computers for other people to use them.  **Do this if you are completely finished working**, or if your future work will be in a new environment.
    - It's similar to throwing your computer or phone in the trash!
    - **You will not be able to recover your work.**
    - Make sure you have saved anything you need to another location (such as the Workspace bucket, GitHub, or your local machine) before you delete your environment.


:::{.notice}
You can also **delete the environment but keep the Persistent Disk** (this is like keeping the hard drive while throwing away the rest of the computer). However in practice this is rarely preferable. You will continue to be charged for the Persistent Disk, and the **Persistent Disk is both more expensive and less stable than your Workspace bucket**. Anything that you want to keep long-term should be moved to your Workspace bucket.

Some examples of when you might want to delete the environment but keep the persistent disk:

- You need to make certain types of changes to the cloud environment, which require you to delete and then recreate the environment. The PD allows you to safely delete your old environment and then attach the PD to the new environment, preserving your files.
- You will not be using the cloud environment for a while **AND** it would be difficult to recreate the contents of the disk. Sometimes there may be files (such as intermediate results or complicated package installations) that don't need to be preserved long-term, but would be inconvenient to replace. The Persistent Disk can be used to keep those files around until you are ready to return to them, without incurring the cost of maintaining a paused cloud environment. Just keep in mind that (1) there is still a cost for the PD itself, which depends on the size of the PD, and (2) the PD is not backed up, so the files may be lost if something goes wrong with your cloud environment or PD.
:::

### Pause RStudio {#pause_rstudio}

:::{.borrowed_chunk}

When you are not actively performing an analysis (but will be returning soon), you should “pause” your cloud environment to minimize costs. This will release the CPU and memory resources for other people to use. Your files will be saved and will continue to accrue a small storage cost.

Before pausing, it’s a good idea to transfer any important files out of your cloud environment. While a paused environment does preserve your files, it has no backup mechanism, so if anything happens to your cloud environment those files will be lost. If there is anything you would like to save permanently, it’s a good idea to copy it to another location, such as the Workspace bucket, GitHub, or your local machine.

**To pause your cloud environment**:

1. You can view costs and make changes to your cloud environments from the panel on the far right of the page.  If you don’t see this panel, you may need to scroll to the right.  Running environments will have a green dot, and paused environments will have an orange dot.

    <img src="04-hands-on-rstudio_files/figure-html//16s-TjOg19RrkxS9sM9fGfD0M_WIxlw-e8PFWDymjvRU_g230ed3a46c7_0_0.png" alt="Screenshot of the RStudio interface. The cloud environment panel on the right is highlighted." width="100%" />

1. Hovering over the RStudio icon will show you the costs associated with your RStudio environment.  Click on the RStudio icon to open the cloud environment settings.

    <img src="04-hands-on-rstudio_files/figure-html//16s-TjOg19RrkxS9sM9fGfD0M_WIxlw-e8PFWDymjvRU_g230ed3a46c7_0_6.png" alt="Screenshot of the cloud environment panel.  The RStudio icon is highlighted." width="100%" />

1. Click the Pause button to pause RStudio.  This will take a few minutes.

    <img src="04-hands-on-rstudio_files/figure-html//16s-TjOg19RrkxS9sM9fGfD0M_WIxlw-e8PFWDymjvRU_g230ed3a46c7_0_231.png" alt="Screenshot of the RStudio cloud environment settings. The Pause button is highlighted." width="100%" />

1. When the environment is paused, an orange dot will be displayed next to the RStudio icon.  If you hover over the icon, you will see that it is paused, and has a small ongoing cost as long as it is paused.  When you’re ready to resume working, you can do so by clicking the RStudio icon and clicking Resume.

    <img src="04-hands-on-rstudio_files/figure-html//16s-TjOg19RrkxS9sM9fGfD0M_WIxlw-e8PFWDymjvRU_g230ed3a46c7_0_237.png" alt="Screenshot of a Terra Workspace Dashboard. The RStudio icon in the far right panel is highlighted.  It has an orange dot next to it indicating the cloud environment is paused." width="100%" />

:::{.notice}
You can also pause your cloud environment(s) at https://anvil.terra.bio/#clusters.
:::
:::

### Delete RStudio {#delete_rstudio}

:::{.borrowed_chunk}

1. Pausing your cloud environment only temporarily stops your work. When you are ready to delete the cloud environment, click on the RStudio icon on the right-hand side and select “Settings”.  If you don’t see this icon, you may need to scroll to the right.

    <img src="04-hands-on-rstudio_files/figure-html//1eypYLLqD11-NwHLs4adGpcuSB07dYEJfAaALSMvgzqw_ge1182913a6_0_41.png" alt="Screenshot of the Workspace page. The RStudio icon associated with the cloud environment is highlighted. The Settings button is also highlighted" width="100%" />

1. Click on “Delete Environment”.

    <img src="04-hands-on-rstudio_files/figure-html//1eypYLLqD11-NwHLs4adGpcuSB07dYEJfAaALSMvgzqw_ge1182913a6_0_20.png" alt="Screenshot of the cloud environment popout. 'Delete environment' is highlighted." width="100%" />

1. If you are certain that you do not need the data and configuration on your disk, you should select "Delete everything, including persistent disk".  If there is anything you would like to save, open the compute environment and copy the file(s) from your compute environment to another location, such as the Workspace bucket, GitHub, or your local machine, depending on your needs.

    <img src="04-hands-on-rstudio_files/figure-html//1eypYLLqD11-NwHLs4adGpcuSB07dYEJfAaALSMvgzqw_ge1182913a6_0_46.png" alt="Screenshot of the cloud environment popout. 'Delete everything, including persistent disk' is highlighted." width="100%" />

1. Select "DELETE".

    <img src="04-hands-on-rstudio_files/figure-html//1eypYLLqD11-NwHLs4adGpcuSB07dYEJfAaALSMvgzqw_ge1182913a6_0_51.png" alt="Screenshot of the cloud environment popout. 'Delete' is highlighted." width="100%" />

:::{.notice}
You can also delete your cloud environment(s) and disk storage at https://anvil.terra.bio/#clusters.
:::
:::
