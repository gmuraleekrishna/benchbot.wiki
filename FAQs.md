## Installation fails with an error "[Errno 13] Permission denied: '...' Consider using the  \`--user\` option or check the permissions."

Pip on your system is not currently configured to work without root permissions. The BenchBot installer does not run `pip install` commands as the root user, & should not need to.

Please update your system to allow use of pip without requiring root. A simple solution is to create a virtual environment that is sourced in your `.bashrc`:

```
u@pc:~$ python3 -m venv --system-site-packages myvenv
u@pc:~$ echo "source $(pwd)/myvenv/bin/activate" >> ~/.bashrc
```
