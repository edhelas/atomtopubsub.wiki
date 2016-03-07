# Debian Installation

This tutorial should work for Ubuntu, as well as any Debian derivative

## Requirements

* Python
* GIT Core
* PIP
* feedparser
* jsonpickle
* sleekxmpp
* termcolor
* screen

## Installation of Requirements

### Python

    sudo apt-get install python

### Git Core

    sudo apt-get install git-core

### Python PIP

    sudo apt-get install python-pip

### Python FeedParser

    sudo pip install feedparser

### Python Pickle

    sudo pip install jsonpickle

### SleekXMPP

    sudo pip install sleekxmpp

### TermColor

    sudo pip install termcolor

### GNU Screen

    sudo apt-get install screen

## Getting the Code

    cd /opt/
    git clone https://github.com/edhelas/atomtopubsub.git
    chmod -R 777 /opt/atomtopubsub/
    chown -R www-data:www-data /opt/atomtopubsub/
    cd /opt/atomtopubsub/
    mv config_default.py config.py

## Configuration

Edit the config.py file, as per the notations inside the file.

## Running AtomToPubsub

    screen -S atomtopubsub
    sudo -s -u www-data
    python atomtopubsub.py

## Detaching the Console

Use CTRL+A, then CTRL+D to detach the console.

## Re-attaching the Console

    screen -R atomtopubsub

## Stopping AtomToPubsub

There is no graceful way to shutdown atomtopubsub as of yet.  Current known methods are:

* In the time between refreshes, press CTRL+X
* Once the screen session is detached, you can run sudo killall python

## Notes

* The XMPP account must be authorized to create Pubsub node on the server(s).
* The "key" of each feed of the configuration file will be the name of the Pubsub node
* AtomToPubsub will try to fill the title and the description of the Pubsub node from the title and the subtitle of the Atom node

## Updating

    cd /opt/atomtopubsub
    git pull

## Clearing the Cache

If all else fails and you want to retest or resubmit a job, you may find that the cache will tell atomtopubsub that the job is already complete, and will skip.

To fix this, you can delete the cache file and run the job again.

    rm -f /opt/atomtopubsub/cache.pkl