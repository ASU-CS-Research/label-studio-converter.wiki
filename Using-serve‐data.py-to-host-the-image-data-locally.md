Navigate to the directory of image files you plan on hosting, as well as knowing the desired port to allow access to the images. 

Copy `serve-data.py` into the directory of **image files**. Then, run the following command:

```
python3 serve-data.py <port number>
```

Which will begin the hosting server. 

There are two ways to keep this process running in the background: 

* **[Quick but unstable solution]** Use `screen` to keep the process running, by using a command such as `screen -S hosting_{directory_identifier}_{detect_or_seg}`, running the `python3` command above, and then pressing `Ctrl a` then `d` to detach from the screen session. If this screen session is closed or if `serve-data.py` crashes, the process will not restart, making this very unstable.

* **[Better but longer solution]** Use `systemd` to make sure the processes are always running/ always restarts after errors. 