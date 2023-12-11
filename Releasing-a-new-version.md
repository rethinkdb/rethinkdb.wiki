# Release process

## Foreword

The release process includes several steps and some of the steps may depend on other communities. Make sure you did not miss any instructions, because it can result in frustration within the community.

It is a good practice to organize a "release party", where you collect one maintainer from every affected team to help your work. In case you know all the drivers' release process and you have access to the necessary secret keys or even you are just pushing out a bug fix in the DB you'll probably not need to organize anything.

## Pre-Prerequisites

1. The web UI's update checker will need its version updated.  Regenerate the web assets with the proper tag for the to-be-released version.  You will generally want to do this before tagging the git repo.  The PVERSION option lets you override automatic version generation based on the git tag.  Checkout the branch `old_admin`: https://github.com/rethinkdb/rethinkdb/tree/old_admin and read its instructions.  Currently, after making a checkout or worktree located at `/rethinkdb`, if your new version is 1.10.15, run

    cd /rethinkdb
    ./configure --fetch all
    make clean
    make PVERSION=1.10.15 -j8 generate

Then inspect the generated file, `src/gen/web_assets.cc`, to ensure it has the correct version and minimal diff.  (The build system has issues where the old version might be cached.)  Then copy `src/gen/web_assets.cc` to the proper repo and commit the regenerated file.

It must be run from `/rethinkdb` because (unfortunately) some absolute paths get emitted.  See https://github.com/rethinkdb/rethinkdb/issues/7136 .

## Prerequisites

To start the release process you will need to make sure all the requirements below are satisfied.

* You have the signing keys in your keychain
* You have all the necessary package versions you would like to release -- for s390x packages ask help from @gabor-boros
* You have upload access on the [download server](https://download.rethinkdb.com)
* `git` is installed on your machine
* [optional] [Docker](https://www.docker.com/products/docker-desktop) is installed on your machine
* [optional] DigitalOcean Token

## Steps

### [Step 1] Housekeeping

1. Make sure that the milestone/project belonging to the release does not contain any open issues.  Either fix them, or move them to a future milestone.

2. Check if the documentation is updated where it's needed. This step means to - at least - have the documentation ready for update (merge) before releasing. Do **NOT** merge documentation for API changes to the docs repo's `master` branch until the release happens.  (The website would be updated too early.)  You could use a staging branch to accumulate such changes.

3. Check that install instructions (required packages, building from source, etc.), not just API docs, are ready for update, if needed.

### Uploading the new package

During this step, we will upload the new packages to the download server. Please pay attention during this step.

_Note 1: Not everyone has the same rights on this server. Only those can upload who can access the release keys._

_Note 2: Please keep in mind that uploading a binary will make the release public immediately._

#### Ubuntu/Debian

In case of apt repos, we sign the repos, so you do not need to sign the package you would like to upload one by one.

Ubuntu/Debian and Raw distribution uploads are simple. Go to the [upload page](https://download.rethinkdb.com/#browse/upload), select the repo - `ubuntu-<DISTRO_NAME>` or `debian-<DISTRO_NAME>` in this case -, select the file to upload, and hit the upload button.


#### CentOS/RHEL

In case of yum we can not sign the repo itself, this means you will need to sign the packages before uploading. Although no mechanism blocks you to upload an unsigned package, those who would like to download will see a gpg-check error if the package is not signed. Please pay extra attention for this step.

To sign the packages manually, you need the signing key mentioned in the prerequisites section. Also, if you are not using CentOS, you will need docker too. In this step, I assume you have docker installed, and you have every necessary .rpm package and the signing key (both public and private) in your working directory.

First of all, start a centos docker container:

```bash
docker run -it -v "$(pwd)":/home/root/ centos:latest bash
docker exec -it <CONTAINER_ID> bash
```

Now we will continue our work within the container.

Before signing anything, you will need to prepare the container for signing. To prepare the container run the following.

Update the system and install necessary packages

```bash
$ yum update -y 
$ yum install -y rpm-sign pinentry
```

Start the gpg agent

```bash
$ gpg-agent --daemon --use-standard-socket --pinentry-program /usr/bin/pinentry-curses
```

Now change directory to the mounted one and import keys

```bash
$ cd /home/root
$ rpm --import <PUBLIC_KEY>
$ # Verify that the keys are imported successfully
$ rpm -q gpg-pubkey --qf '%{NAME}-%{VERSION}-%{RELEASE}\t%{SUMMARY}\n'
$ echo "%_signature gpg" > ~/.rpmmacros
$ echo "%_gpg_name RethinkDB" >> ~/.rpmmacros
$ # Import secret key
$ gpg --import <SECRET_KEY>
```

At this point you should have everything to start signing packages. Let's sign the rpm packages you have

```bash
$ rpm --resign <PACKAGE_NAME>.rpm
```

Since you worked in the mounted volume, all the file changes are represented on your host OS too. The next step is to upload the packages to the download server. In case of the yum repository we have only one repo, called `centos`. Go to the [upload page](https://download.rethinkdb.com/#browse/upload), select the `centos` repo, select the file to upload, fill the directory field and hit the upload button. The directory field must follow the format of `<CENTOS_VERSION>/<ARCH>`. For example: `6/i686` or `7/x86_64`.

#### Raw

Uploading raw files are the easiest. Go to the [upload page](https://download.rethinkdb.com/#browse/upload), select the `raw` repo, select the file you want to upload, select a directory - `dist` or `osx` or `windows` - and click the upload.

To summarize this step:

* Upload .deb packages to the corresponding apt repo
* Sign .rpm packages manually
* Upload .rpm packages to the corresponding directory
* Upload raw distributions including macOS release, Windows release, source distribution

### [Step 2] Update the website

Update the [_config.yaml](https://github.com/rethinkdb/www/blob/master/_config.yml#L13)'s version to make sure the website visitors are informed about the changes. Do **NOT** merge the PR yet, that will come in the last step; again, we would like to avoid confusions

### [Step 3] Driver releases

At this point we have released the database, but we did not release drivers yet. Right now we are supporting the Javascript, Java, Python and Ruby drivers and we are responsible for those drivers. This means we need to ensure all the drivers supporting the new features of the release. When you reach this point you should have a release (candidate) for these drivers. Your task now is to release the drivers.

Every driver has its own release mechanism and best practice for releasing. For example, in case of the Ruby driver the release happens manually compared to the Python one which releases to PyPi on git tag creation.

For more information about releasing the drivers you need to ask the driver maintainers about a) how to release or b) could they release the driver for you. As mentioned in the foreword, it is a good practice to organize a "release party" to reduce the stress on yourself, make sure no blockers raised during the release and so on.

### [Step 4] Create Docker images

The apt and yum repos are updated, hence we can create the new Dockerfiles we want. Navigate to the [dockerfiles repo](https://github.com/rethinkdb/rethinkdb-dockerfiles) and follow the instructions described there. As an end result, you will need to open a PR for the docker maintainers to update the docker images we have on [hub.docker.com](https://hub.docker.com/_/rethinkdb). It is your responsibility to take care of the PR until its merged.

### [Step 5] Update Homebrew formula

It is important to keep Homebrew up to date, so now you will be a Homebrew contributor too. Clone the homebrew-core repository, and find the [RethinkDB formula](https://github.com/Homebrew/homebrew-core/blob/master/Formula/r/rethinkdb.rb). You will see the download url, sha256 hash of the dowloaded content and so on. Please update the formula accordingly to the changes introduced in the DB, but at least the url and sha256 hash. It is your responsibility to take care of the PR until its merged.

### [Step 6] Create a new DigitalOcean Marketplace image

This step is an interesting step. And this can be done after uploading to the packages whenever you would like to. Since we have a collaboration with DigitalOcean - and we have a marketplace image for RethinkDB - we need to keep that image up to date. The process of the marketplace image update continuously changing as their platform improves. For the latest information, you can ask @gabor-boros or you can check DigitalOceans vendor portal.

All in all, you will have to create the image anyway. To build the image - in case you have access to the DigitalOcean Marketplace Token - check the [rethinkdb-digitalocean repo](https://github.com/rethinkdb/rethinkdb-digitalocean) for the image creation instructions. Without access, you won't be able to build the repo, but you can request a token from the core members, who has access to the DigitalOcean team.

### [Step 7] Communication

Finally. We reached the end of the release process. This is - almost - the most pleasuring part, the communication.

We have everything prepared for the communitcation. Let's see what we did so far:

* Built the binaries
* Prepared PR(s) for documentation update
* Uploaded and signed the binaries we've built
* Prepared the website update PR
* Released the officially supported drivers
* Updated and/or created the Dockerfiles and opened a PR for the Docker maintainers
* Updated Homebrew's RethinkDB formula
* Submitted the DigitalOcean image update (even if it is waiting for approval)

This sounds amazing, we are almost done. What we need to do is to get rid of the loose ends.

First of all, on the download server, the `raw` repo contains a file called [latest_version.txt](https://download.rethinkdb.com/#browse/browse:raw:latest_version.txt). This file is checked by the RethinkDB web UI to decide if it needs to show an update message or not. Update this file to contain the latest version number.  (Note:  For 2.4.1, the file has been rolled back to 2.4.0.  This is because 2.4.1's update checker uses the web assets that were generated for 2.4.0.) 

Secondly, you will need to merge those PRs which are put on hold until this point. By these PRs I mean the `www` repo's version bump PR, documentation update PR(s) and so on. When this is done we are basically done, and we just need to "promote" the new release.

Let's start the promotion by merging the blog post. Now grab the URL of the post (after the deploy finished successfully), and save it, you will need that later.

Quickly phrase two or three sentences about the release just as we did with [this tweet](https://twitter.com/rethinkdb/status/1207730230175191043) and share it on the following platforms:

* HackerNews
* Twitter (with the official Twitter account - @kittybot can help with this)
* Discord
* Slack
* Reddit

You reached the end of the release process. Get a champagne and celebrate with the others!