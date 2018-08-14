# Downloading

Some of the files in the tutorial are rather large. Thus if you are wanting to use the files in the tutorial you will need to use `git-lfs` when cloning the repository otherwise the large files will not be downloaded (namely .log files). If this is the case you will need to install the git lfs plugin. Once installed simply run:

```
git lfs clone  https://github.com/JoshuaSBrown/QC_Tools.git
```

If you have difficulty with git lfs you can use the standard `git clone` command to download all but the Gaussian .log files. You can still go through the tutorials but now you will first need to run Gaussian calculations yourself using the provided .gjf files. Once you have generated the .log files you should be able to proceed through the tutorials without difficulty. 