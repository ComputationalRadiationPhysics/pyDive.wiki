Welcome to the pyDive wiki!


These a just some notes from a discussion with @Heikman.

modules needed
```python

```


how to start ipython parallel session:
```bash
# 4 cores
# mpi is a directory with config files (should be set up by admin)
# ~/.ipython/profile_mpi -> change ipcluster_config.py
ipcluster start -n 4 --profile=mpi &
```