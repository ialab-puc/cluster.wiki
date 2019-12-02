### Canceling jobs
```bash
scancel 1234                           # cancel job 1234
scancel -u myusername                  # cancel all my jobs
scancel -u myusername --state=running  # cancel all my running jobs
scancel -u myusername --state=pending  # cancel all my pending jobs
```

### Environment variables
SLURM copies your environment variables by default. You don't need to tell it to set a variable on the command line for sbatch. Just set the variable in your environment before calling sbatch.

SLURM also sets helpful environment variables of it's own that can be used anywhere in your scripts. You can find a comprehensive list of these environment variables in the official SLURM [documentation](http://slurm.schedmd.com/sbatch.html#lbAG).




# Refs
* https://rc.byu.edu/wiki/index.php?page=SLURM+Tips+and+Tricks