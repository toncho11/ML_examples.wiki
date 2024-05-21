### This article explains how to change the download folder in the Python packages [MNE](https://github.com/mne-tools/mne-python) and [MOABB](https://github.com/NeuroTechX/moabb). Note that your default MNE folder will still be used for other tasks.

For example you could have you databases already downloaded and cached at a specific location you would like to reuse or simply you do not have enough space on the drive where your current MNE folder is located.

On Windows the MNE folder is by default: `c:\data\` and on Linux `~/mne_data/`

**It is important not to delete your old MNE folder.** It will still be used for other functionalities such as storing the results from the execution of your pipelines. Otherwise you need to find a way to change the folder for these as well which is not documented. 

Example 1:

```
from mne import get_config, set_config
print("Change MNE folder")
set_config('MNE_DATA', '/path_to_my_new_data_directory') #weibo2014 will be available as /path_to_my_new_data_directory/MNE-BIDS-weibo2014/sub-9
new_path = get_config("MNE_DATA")
print(f"The download directory is currently {new_path}")
print("done change MNE folder") 
```

Example 2:

```
from moabb.utils import set_download_dir
set_download_dir("/newlocation/")
```

Notes:
* `set_download_dir` is a MOABB wrapper for set_config('MNE_DATA','/path_to_my_new_data_directory/')
* you need to check if you are specifying the "data" folder or the folder containing the "data" folder - example 1 and 2 can differ in this. When using `set_config` you specify the data folder itself (by default `c:\data\` and on Linux `~/mne_data/`)
* once changed the new location will be used by all Python scripts and for the next execution of your script (please check!)

I recommend first testing the folder changing script code before using it in your main processing script. There can be bugs and inconsistencies in MNE and MOABB.
