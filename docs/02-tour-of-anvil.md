# Tour of AnVIL

## Introduction

AnVIL consists of several different pieces that work together to provide researchers with the things they need to carry out their analyses.

<img src="02-tour-of-anvil_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_h66921c4e16512379_0_119.png" alt="Diagram showing different parts of the AnVIL ecosystem." width="80%" style="display: block; margin: auto;" />


It can be easy to start thinking of AnVIL as just the computing platform (Terra), and that is indeed where you will spend the majority of your time. But AnVIL also includes:

- The AnVIL Data Catalog, providing secure access to a large collection of high-interest genomic datasets, along with the [AnVIL Data Explorer](https://explore.anvilproject.org/datasets) to help you find and import these datasets into your own research.
- [Dockstore](https://dockstore.org/) for finding and sharing analysis pipelines, which can be imported into AnVIL with the click of a button.
- The [community support forum](https://help.anvilproject.org/), where you can interact with other AnVIL users as well as members of the AnVIL team to find help and hear about what people are doing on AnVIL.
- The [AnVIL Portal](https://anvilproject.org/), AnVIL’s primary website, containing documentation and FAQS, announcements about new features and datasets, upcoming events, and more.

In this chapter we will take a brief tour of the broader AnVIL ecosystem, showing you how to access these resources, before diving into the Terra interface.

:::{.reflection}

Follow along with these callout boxes to practice getting comfortable with AnVIL!

:::

## Community: Portal and Forum

A great way to start your AnVIL journey! Through the portal and support forum you can learn more about AnVIL and get answers to your questions.

### AnVIL Portal

The AnVIL Portal ([anvilproject.org](https://anvilproject.org/)) is the central hub of the AnVIL ecosystem. Here you can find links to the many components of AnVIL, as well as documentation and important announcements.

<img src="02-tour-of-anvil_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_g3fb902435d4_1_4.png" alt="Screenshot of the AnVIL Portal home page." width="80%" style="display: block; margin: auto;" />


We’ve highlighted a few items that may be useful to you:

- Click on the cards to access important AnVIL tools including Terra and Dockstore, which we will discuss in more detail below.
- Check the menu at the top of the page:
  - **AnVIL Data Explorer** lets you find and access datasets hosted by AnVIL
  - **Learn** contains documentation and tutorials

<img src="02-tour-of-anvil_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_g3fb902435d4_1_20.png" alt="Screenshot of the 'Learn' page on the AnVIL Portal." width="80%" style="display: block; margin: auto;" />

At [anvilproject.org/learn](http://anvilproject.org/learn), you can find documentation and tutorials for many of AnVIL’s features.


### Support Forum

Through the [AnVIL community forum](https://help.anvilproject.org/) you can find help and interact with the AnVIL team and the broader AnVIL community. Members of the AnVIL team regularly monitor the forum and respond to questions.

<img src="02-tour-of-anvil_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_g3fb902435d4_1_49.png" alt="Screenshot of the AnVIL community support forum. The search box is highlighted." width="80%" style="display: block; margin: auto;" />


Try searching to see if anyone else has had the same question, or post a new topic so that others can benefit from seeing how your question was resolved.

:::{.reflection}

**Try it yourself!**

Head to  [help.anvilproject.org](https://help.anvilproject.org/) and use the searchbox to find posts from real AnVIL users and AnVIL Team members.

Here are some suggestions of topics that you may be interested in:

- GTEx
- Galaxy
- Billing

Or search for other topics that interest you.

:::


## Data: Data Explorer

The AnVIL Data Explorer ([explore.anvilproject.org/datasets](https://explore.anvilproject.org/datasets)) lets you browse the datasets that are available on AnVIL and import them into Terra for analysis with the click of a button.

<img src="02-tour-of-anvil_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_g3fb902435d4_1_28.png" alt="Screenshot of the AnVIL Data Explorer. The search box is highlighted" width="80%" style="display: block; margin: auto;" />

Search by name to find specific datasets, or filter by a variety of facets such as, Diagnosis, Phenotype, or Consent Group.

Click on a dataset name for more detailed information.

<img src="02-tour-of-anvil_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_g3fb902435d4_1_33.png" alt="Screenshot of the page for an individual controlled-access dataset in the AnVIL Data Explorer. The 'Request Access' button is highlighted." width="80%" style="display: block; margin: auto;" />

AnVIL hosts many controlled-access datasets, which are tagged "Access Required". Click on the "Request Access" button to apply for access. You can find more information in the documentation on [Requesting Data Access](https://anvilproject.org/learn/find-data/requesting-data-access).

<img src="02-tour-of-anvil_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_g3fb902435d4_1_37.png" alt="Screenshot of the page for an individual dataset for which access has been granted. The 'Export' button is highlighted." width="80%" style="display: block; margin: auto;" />

For data which you have permission to access, click on the "Export" button to see options for working with the data, including sending it to Terra for analysis or downloading it to your local machine.

:::{.reflection}

**Try it yourself!**

Head to ([explore.anvilproject.org/datasets](https://explore.anvilproject.org/datasets)) and try to find out:

- How many open-access datasets are available on AnVIL?

  - <details> <summary>Hint </summary> Filter for Access:Granted </details>

- What GTEx datasets are available on AnVIL?

  - <details> <summary>Hint </summary> Search for "GTEx" </details>

:::

You can find more information about working with data on AnVIL at:

- [AnVIL Data Explorer Guide](https://explore.anvilproject.org/guides)
- AnVIL documentation on [Finding Data](https://anvilproject.org/learn/find-data)
- [Data on AnVIL](https://hutchdatascience.org/Data_on_AnVIL/) webbook


## Compute: Dockstore and Terra

Finally, let's look at how you compute on AnVIL. There are two major components here:

- **Terra** is where you run analyses, both interactive (Jupyter, RStudio, Galaxy) and batch-submitted (WDL).
- **Dockstore** is a repository of WDL workflows, which you can import into Terra with the click of a button.

### Terra

Terra is where you will spend the majority of your time on AnVIL, analyzing your data. In the next couple of chapters, you will work through some hands-on activities in Terra, where you will set up a Workspace of your own and start up a cloud environment. For now, watch this video tour of Terra to help you get oriented and see what it's like to work on AnVIL.

(This video is a recording from our live AnVIL 101 workshop. It should automatically jump to touring a Terra Workspace, but in case it doesn't, the relevant segment runs from 37:15-51:45)

<iframe width="800" height="250" src="https://www.youtube.com/embed/LKoOEpA8NMk?si=2q7T_GGb8UUrYX3m&amp;start=2235&amp;end=3104" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


### Dockstore

[Dockstore](https://dockstore.org/) provides a catalog of thousands of reusable workflows which can be used across different platforms, including AnVIL. AnVIL supports workflows written in **Workflow Description Language (WDL)**.

<img src="02-tour-of-anvil_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_g3fb902435d4_1_41.png" alt="Screenshot of the Dockstore website." width="80%" style="display: block; margin: auto;" />

You can search for workflows by name, author, or organization, among other features.

Click on the name of a workflow to view more details.

<img src="02-tour-of-anvil_files/figure-html//1vJebvBQH_U80gDBvj_1d0USMnhaB3jiavWTLQDhgRuw_g3fb902435d4_1_45.png" alt="Screenshot of the page for an individual workflow on Dockstore. The 'AnVIL' button is highlighted." width="80%" style="display: block; margin: auto;" />

From here you can import the workflow into AnVIL with the click of a button.

:::{.reflection}

**Try it yourself!**

Head to [dockstore.org](https://dockstore.org/) and use the searchbox to find GATK workflows.

:::

You can find more information about running workflows on AnVIL in the AnVIL documentation on [Running Analysis Workflows](https://anvilproject.org/learn/run-analyses-workflows).

## Wrap-up

This concludes our overview of the AnVIL ecosystem. Now it's time to jump into Terra for some hands-on practice computing on AnVIL!
