The goal is for any scripts that you create to be runable by anyone with access to the input data. Our strategy relies on each person editing two files in their GitHub repositories that are not tracked and are specific to each project: `00-paths.R` and `project.json`.

First, the `.gitignore` file in every repository should contain the lines:
```
# don't overwrite other people's paths please
exogieo.json
scripts/00-paths.R
```

This allows you to personalize this to each of your computers and not have your customizations overwritten by others writing to the repository.

The file `00-paths.R` tells R where to find `project.json`, and loads it into your environment.

```r
###############################
### Locate the $HOME directory
home <- Sys.getenv(x = "R_USER", unset = NA)
if (is.na(home)) stop("Cannot find 'HOME' from environment variable s.")

### Find the JSON path information in the appropriate directory.
jinfo <- file.path(home,"GitHub", "exogieo","exogieo.json")
if (!file.exists(jinfo)) stop("Cannot locate file: '", jinfo, "'.\n", sep='')
## parse it
library(rjson)
temp <- fromJSON(file = jinfo)
paths <- temp$paths
detach("package:rjson")
### clean up
rm(home, jinfo, temp)
```

The file `project.json` points to each directory on your machine, specific to you, and loads them into a dataframe called `paths`.

```json
{
  "paths" : {
      "drakeout"  : "/fs/ess/PAS1695/projects/exogieo/data/drake-output",
      "box" : "C:/Users/muni11/Box/exogieo/data",
      "phi" : "T:/Labs/Spakowicz/projects/exogieo"
  }
}
```

At the start of each `.Rmd` file, you would include the line `r source(00-paths.R)`, typically in the setup code block that loads libraries and whatnot. Then, calling on data is typically done using `file.path()` with the `paths` object and the file name.

```r
data <- file.path(paths$drakeout, "seqtab.csv")
```

