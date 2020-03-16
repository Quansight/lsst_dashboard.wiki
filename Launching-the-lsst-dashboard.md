## Quick Guide to launching the dashboard on lsst-dev    
   
log in to lsst-dev  
`ssh yourname@lsst-dev01.ncsa.illinois.edu`


clone repos
```
https://github.com/lsst-dm/qa_explorer -> the tickets/DM-21335 branch
https://github.com/lsst/obs_base -> the tickets/DM-21335 branch
https://github.com/lsst/pipe_tasks -> the tickets/DM-21335 branch
```


Run the following (or modify .bashrc):  

```
source /software/lsstsw/stack/loadLSST.bash
setup lsst_distrib
setup -k -r ~/jhome/qa_explorer/
setup -k -r ~/jhome/obs_base/
setup -k -r ~/jhome/pipe_tasks/
```

upgrade packages: 
```
pip install --index-url https://test.pypi.org/simple/ --user holoviews==1.13.0b2
pip install --user --upgrade panel==0.9.1 holoviews bokeh==2.0.0
pip install --user geopandas  
pip install --user kartothek  
```
  
Clone the lsst-dashboard, the install it  
`pip install --user -e .`  
  
Launch the dashboard 
`lsst_data_explorer`  
  
The directions on the screen give an ssh command can be copied to run locally. Something similar to this:  
`ssh -N -L 20000:lsst-dev01:20000 -L 20001:lsst-dev01:20001 kcpevey@lsst-dev01.ncsa.illinois.edu`

