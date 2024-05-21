This explains how to change the download folder in the python packages MNE and Python:

It is important not to delete your old MNE folder. It will be still used for other functionalities such as storing the results from the execution of your pipelines. Otherwise you need to find a way to change the folder for these as well which is not documented. 

Example 1:

```
from mne import get_config, set_config
print("Change MNE folder")
set_config('MNE_DATA', '/path_to_my_new_data_directory/')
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
* `set_download_dir` is a MOABB wrapper for `set_config`
* you need to check if you are specifying the "data" folder or the folder containing the "data" folder. In example 1 it is the "data" folder itself that contains all the downloaded databases directly.
