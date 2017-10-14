The steps described in this article were developed for [this commit](https://github.com/tanzquotient/tq_website/commit/238c0fbb66560df996e5186fef9a141d769c726c). It took a long time to arrive at this solution. So now that you're here: it's not because you're stupid!

# Scenario:
You try to migrate using our ```scripts/makemigrations.sh``` and ```scripts/migrate.sh``` scripts.<br>
When you run ```makemigrations.sh```, everything is fine and you get a list of (external) apps for which updates exist:
![output of makemigrations.sh](https://github.com/tanzquotient/tq_website/blob/master/docs/img/example_makemigrate.png)
But when you run ```migrate.sh```, you get the following error message:
![error output of migrate.sh](https://github.com/tanzquotient/tq_website/blob/master/docs/img/example_migrate.png)
# Solution:
- Locate the Python packages corresponding to the Django apps that are listed by ```makemigrations.sh```.
- Find the entries (and therefore the versions) of the packages in our ```configurations/python-requirements```. In the images above, the affected packages are ```cmsplugin-filer```, ```django-filer``` (not sure if both are needed... if in doubt, just upgrade all candidates) ```djangocms-googlemap```, ```djangocms-inherit``` and ```djangocms-link```.
- Search for the packages on [PyPI](https://pypi.python.org/pypi) and get the newest version.
- Update ```python-requirements.txt``` to the new values.<br>
**Always use == to indicate versions, never use >= !**<br>
  Reason: Package upgrades might break our images. So if external package A is updated and the new version would break our build, we don't notice this. But when somebody tries to build our docker image at some point in the future, the build fails, although it has always worked before! Then it's difficult to find the correct package version that were in use at the time when the dependency was added/updated.
- Rebuild the image; the following code should be run in the parent directory that contains all code:
```shell
docker-compose build
```
- Actually perform the migrations:
 ```shell
scripts/makemigrations.sh
scripts/migrate.sh
```
- Don't forget to update [the table of our dependencies](https://github.com/tanzquotient/tq_website/wiki/Python-packages)!