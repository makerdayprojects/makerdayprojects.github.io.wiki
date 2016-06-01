The Raspberry Pi is a complex device.
The key to successful workshop is to have a simple project that allows most people
to have a positive win before they finish.
NB This does not mean they have to finish the complete project,
but make enough progress to see something happen.

_Strong suggestion_. Have a "Things to try next" flyer so that people can discover how to carry on afterwards.

In the 1st instance roll out a software only project.
Using the same project across all the Pi workstations is a good idea.
There are a number of projects developed for school children
on the Raspberry Pi foundation website
(for instance [Wac A Block](https://github.com/raspberrypilearning/minecraft-whac-a-block-game)).

## Top Tips

* Choose and set up the project so no network access is needed

* Make sure the keyboard and locale are configured correctly (configure a single SD card and then clone it.

* Have spare SD cards already set up

* Keep it simple, Have people all doing the same project

* Have an info sheet with names of local suppliers and some suggestions on what to do next. #TODO Create a template

* Use a http://box.com account to create cloud storage on the Pi (see below)

## Possible projects

*  [Wac A Block](https://github.com/raspberrypilearning/minecraft-whac-a-block-game).
    Assumes kids can use Minecraft witha keyboard which is not always true.
*  [Make Music in Sonic Pi](https://www.raspberrypi.org/learning/getting-started-with-sonic-pi/worksheet/). NB Will needs headphones
*  #TODO Add more


## Handy Things

### Use Cloud Storage on the Pi

[Box.com](https://app.box.com) supports [WebDav](https://en.wikipedia.org/wiki/WebDAV). This allows a Pi
to access a cloud storage account. Processed as follows:

1. Create an account on box.com using a web browser. NB You cannot use 2FA with WebDav
2. On the Pi install the webdav file system `sudo apt-get install -y  davfs2`. When asked \"Should unprivileged users be allowed to mount WebDAV resources?\" say yes
3. Edit the file `/etc/fsatb` and add a line similar to `https://dav.box.com/dav  /home/pi/Box davfs user,noauto,uid=$USER,file_mode=600,dir_mode=700 0 1` (substitute the correct username for `pi`
4. Create a new file `~/.davfs2/secrets` that contains a line like `https://dav.box.com/dav usere@mail boxpassword`.
5. `chmod 0600 ~/.davfs2/secrets`
6. Log out and log back into the Pi
7. 'You can then mount your storage using "mount ~/Box"
