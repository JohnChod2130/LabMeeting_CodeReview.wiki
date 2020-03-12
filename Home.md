Welcome to the LabMeeting_CodeReview wiki!

We will perform code review for my manuscript in preparation. 

I used R version 3.5.0 for the analysis. You'll need to download this to have compatible libraries. 

Let's obtain R 3.5.0 without altering your most recent version of R.

## Step 1. Check version of R. Open a local terminal and type the following commands. NOTE: This is Mac specific.

```
ls -l /Library/Frameworks/R.framework/Versions/

which R

ls -l /usr/local/bin/R
```
![Image1](https://github.com/JohnChod2130/LabMeeting_CodeReview/blob/master/Images/Screen%20Shot%202020-03-09%20at%203.33.40%20PM.png)

The first command should show your current working version.
The second command shows where your R environment is located.
The last command shows that the second command points to the Library/Frameworks directory. 


## Step 2: Move your most recent version up 1 directory.

I noticed when I downloaded R version 3.5.0 via CRAN, it replaced the 3.6 version as the current R version and removed my 3.6 directory. To prevent anything from happening to your R version, first navigate to the correct directory:

```
cd /Library/Frameworks/R.framework/Versions/
```

Now, move version 3.6 up one directory

```
mv 3.6 ../
```

If you also have a 3.5 version of R, move it up one directory

```
mv 3.5 ../
```

## Step 3. Copy my R version 3.5.0 with preinstalled packages

Copy my R version from the ShadeLab HPCC space. On your local system, enter the following:

```
scp user@hpcc.msu.edu:/mnt/research/ShadeLab/3.5 /Library/Frameworks/R.framework/Versions/

```

Navigate to the Version directory

```
cd /Library/Frameworks/R.framework/Versions/
```

Remove the "Current" file

```
rm Current
```

Make the R 3.5 version you just copied from the HPCC your current R version to use within Rstudio

```
ln -s 3.5/ /Library/Frameworks/R.framework/Versions/Current
```

![Image2](https://github.com/JohnChod2130/LabMeeting_CodeReview/blob/master/Images/Screen%20Shot%202020-03-09%20at%203.54.11%20PM.png)

You'll notice how R version 3.6 is located one directory above its original placement and now R version 3.5 is the current working R version. 

You're now ready to work in Rstudio with this version. 

~~Alternative Step 3. Download R version 3.5.0 and install packages~~

~~Copy and paste the following link into your web browser: https://cran.r-project.org/bin/macosx/R-3.5.0.pkg~~

~~Open and install the package.~~

## Step 4. Download github repository

Navigate to the ShadeLab GitHub repository and clone the "Isolate_ExoMetabolitesDynamicsIn_SP" repository to one of your local directories. 

You're now ready to check the reproducibility of the code

Open up Rstudio. Make sure the correct R version is loaded

![Image3](https://github.com/JohnChod2130/LabMeeting_CodeReview/blob/master/Images/Screen%20Shot%202020-03-11%20at%2010.52.26%20PM.png)

Sweet. 

Set your working directory to the Isolate_ExoMetabolitesDynamicsIn_SP directory

```
setwd("/path/to/Isolate_ExoMetabolitesDynamicsIn_SP")
```

## Step 5. Split into groups and code review! 

You'll find Rscripts in 

.../Isolate_ExoMetabolitesDynamicsIn_SP/MassSpec/Rscripts/

And

...Isolate_ExoMetabolitesDynamicsIn_SP/RNAseq/Rscripts/

Decide between groups who will run the following sets of scripts:

1. ReleasedExometabolites_PolarPos.R
2. ClassyFire_PolarPos.R & PlottingClassyFireResults.R
3. diffGeneExpression.R & PCAs.R
4. lfc_analysis & KeggPathwayAnalysis 


## Step 6. Reset your most recent version of R (e.g. 3.6) as your current version. 

Navigate to the directory of interest

```
cd /Library/Frameworks/R.framework/Versions/
```

**Optional**: Delete R version 3.5 

```
rm 3.5/
```

Move your most recent version of R back into your current working directory

```
mv ../3.6 .
```

The "Current" file still points to R 3.5. Delete this file. 

```
rm Current
```

Make your most recent version of R your Current version

```
ln -s 3.6/ /Library/Frameworks/R.framework/Versions/Current
```

Check if it worked

```
ls -l /Library/Frameworks/R.framework/Versions/
```
You should see Current -> 3.6/ 




