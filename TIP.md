## TIP

### Pycharm

If you face unresolved reference issue in pycharm, check below.

1. Right click `www` folder and go `Source root` in `Mark Directory As` and set this.
2. Go `Preferences...` > `Build, Execution, Deployment` > `Console` > `Python Console` and check `add source roots to PYTHONPATH`.
3. If you don't understand previous steps, [This site](http://stackoverflow.com/questions/21236824/unresolved-reference-issue-in-pycharm) helps you to set.
4. Go `Preferences...` > `Languages & Frameworks` > `Django` and input `www` folder for `Django project root`, 
`fb_archive/settings.py` for `Settings` and `manage.py` for `Manage script`. 