## Lab Environment Setup Documentation

Welcome to the Hansen Lab! I have written these docs to help you transition to your new role as a bioinformatician in Dr. David Hansens Lab. This will help you setup your environment and be prepared to run the current pipelines the lab has. For the most part, setup will be pipeline specific, but there are other items that must be setup in order to access data and run analysis on the BYU HPC.

**Requirements**  
A large number of anlaysis that I have run have been on protected RNA sequencing data. This data currently lives in a private group on BYU's High Performance Computing Unit (HPC). In order to access and work with this data, you will first need to set up an account through the Office of Research Computing (ORC) office. You can do that [here](https://rc.byu.edu).

Dr. Hansen will need to give you access to the group that stores the data. It may take a while to see the group show up in your account, but when it does, the group will appear under the `/groups` folder in your home directory.

If you are working with the Synapse Data for long read Isoseq or short read rnaseq data, you will need to be added to the synapse request to work on the data. You will also need to be added to the IRB before you are able to access the data. You will need to contact Dr. Hansen for this process which will likely involve the [Research Administration Office (RAO)](https://rao.byu.edu).

While that is being setup, Dr. Hansen will most likely give you access to the unrestricted group which will have data that isnt protected. You can run some of the pipelines on this dataset to get a feel for the required inputs and outputs needed. Much of the short read rnaseq data follows the same process as the synapse shortread data.

I will assume you already have a Github since you are viewing this file. Make sure that you commit your work regularly.

**Accounts you should have setup**

1. Office of Research Computing (ORC) account for HPC ssh access ([here](https://rc.byu.edu))
2. Github Account + added to Hansen Lab Group as an Editor ([here](https://github.com/Dr-David-Hansen-Lab))
3. Synapse Account for Data Access Management ([here](https://www.synapse.org))

**Work Tips**

1. utlize VSCode Secure Shell to work on the HPC. You can find more on this [here](https://rc.byu.edu/wiki/?id=Remote+Development+with+VS+Code).
2. Keep your files organized! When you want to run an analysis, make a new folder under an analysis directory, which should be under a project directory. Put all scripts in a script directory, all results in a result directory, and any data in a data directory. I would advise that you use soft links from the data store to the data directory for the analysis to avoid copying multigigabyte files every time.
3. If you want to work from the terminal you can utilize a tool called `cmux`. This is a new terminal app that will allow you to run your terminals as windows in an application. Its super helpful if you still want to sport the terminal as your work environment.
4. Always set up a separate environment for every analysis. This allows your results to be reproducible.
5. Document EVERYTHING! I would recommend that you create a README.md file for every analysis you do and use it like a lab notebook. If you make an assumption, write it down. Keep a tree of file directories that can be referenced by future viewers of your analysis. Also, if you make an environment for an analysis, export it into an env folder so that future you or others can set up the environment just like you had it.

**Notes on work that is incomplete:**

1. **Isoseq data processing**  
   The Isoseq data has been downloaded onto the HPC and I have downloaded and setup the `NF-Core IsoSeq` pipeline to run offline on BYU's HPC. This pipeline will process the isoseq fasta files and give you aligned reads that you can use to get counts of specific isoforms. I chose to use the ULTRA aligner instead of Minimap2 since it has higher resoultion when it comes to visualizing isoforms, where exact alignment matters. (Thats why the pipeline takes forever to run)

> [!WARNING]: The isoseq analysis pipeline has a problem that it heavily chunks the data. This means just running 30 samples, created millions of files that can fill up the inode limits of the HPC scratch directory. I have gotten around this by splitting the samples into batches of 10, which still nearly fills the inode limits. I would look into communicating with the ORC to see if there is a better way to run this analysis.

> [!TIP]: If you set the `NXF_OUTDIR` variable to your scratch directory, you can bypass some of the inode limits of your home directory. Nextflow has many variables you can set at runtime to bypass some of the pipeline defaults. Also, if you are able to get the pipeline to run in under 3 day (I have had issues with this despite tweeking it quite a bit) then you can edit the Nextflow.config file of the Isoseq pipeline to not save intermediate files which cuts down inode usage, but removes the ability to use the `-resume` flag if the pipeline fails mid run.

2. **Short-read RNA-seq Analysis**

This data just needs to run through the SynapseAnalysis Pipeline. The pipeline is the one that was used to process the Galatro RNA seq data ith a few modifications to make the scripts run as part of the pipeline and adjustments to the file paths. This pipeline will produce a counts table for every sample and a combined counts table as well. This could be a lot of data for the Synapse RNA seq data so be aware of that. I would keep your outdir set to the `/nobackup/archive` directory on your HPC account, or if you can, the `/nobackup/archive` directory of a group for your project (this will be separate of the lab group).

The paper this data comes from used a method of combining short read rnaseq data with long read Isoseq data to get a better count of specific isoform usage. You might consider reading it [here]() to understand their methods. You will need to create this pipeline.

I have tried my best to make this easy to setup and follow. But if you have any questions on how to setup the pipelines or having difficulties running the analysis feel free to reach out to me. You can get my contact information from Dr. Hansen.
