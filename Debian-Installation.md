# Debian Installation

This tutorial should work for Ubuntu, as well as any Debian derivative

## Requirements

AtomToPubsub is built using Python 2.6 and use the librairies :

* GIT Core
* PIP
* feedparser
* jsonpickle
* sleekxmpp (version > 1.0, you can download and install it from here http://sleekxmpp.com/)

## Installation of Requirements

### Git Core

    apt-get install git-core

### Python PIP

    apt-get install python-pip

### Python FeedParser

    pip install feedparser

### Python Pickle

    pip install jsonpickle

## Configuration

Rename config_default.py to config.py and set your Atom feeds and your XMPP account configuration.

The XMPP account must be authorized to create Pubsub node on the server(s).

The "key" of each feed of the configuration file will be the name of the Pubsub node

AtomToPubsub will try to fill the title and the description of the Pubsub node from the title and the subtitle of the Atom node

A cache file is created for performance issues