# Syncing Services

Here comes a list of syncing services I personally used with some notes on them. Not all of them where really used in
the Scenarios supported by JFileSync3.


## Bitcasa (discontinued)

Bitcasa is a very nice service for Windows users, for linux they only offer a mounting option, which is not really
what I would like to use.

I ran into some problems with certain encrypted and thus very strange names and was not able to store my project
folders this wa encrypted.

This product is one of the syncing options that think, it is not necessary to sync the files to mobile devices but only
to desktop devices. So mobile users might want to avoid this to protect their mobile plan, really need to have the
data in sync mobile, or are real remote users where there is not a network available in every situation (True for
countries on planet earth. Didn't test this elsewhere.)

## Box.Net

Box.Net is not really a file storage service but an integration point for many online applications. I only tested some
of them and am now using their WebDAV backend for storage purposes with JFileSync3.

Well. It's SLOW. It's really SLOW. but it works reliably.

This product is one of the syncing options that think, it is not necessary to sync the files to mobile devices but only
to desktop devices. So mobile users might want to avoid this to protect their mobile plan, really need to have the
data in sync mobile, or are real remote users where there is not a network available in every situation (True for
countries on planet earth. Didn't test this elsewhere.)

## Copy.com (discontinued)

Just like dropbox, Copy.com supports just one target folder to synchronize. On the other hand Copy.com supports Linux
at the same level as the windows clients, so I was able to work around this with symbolic links.

Copy.com seems to be able to cope with the resulting long and strange file names produced by JFileSync3 in most
situations.

This product is one of the syncing options that think, it is not necessary to sync the files to mobile devices but only
to desktop devices. So mobile users might want to avoid this to protect their mobile plan, really need to have the
data in sync mobile, or are real remote users where there is not a network available in every situation (True for
countries on planet earth. Didn't test this elsewhere.)

## DriveOnWeb

Drive on Web was just a small test scenario for me due to the very limited free space. But it offers WebDAV access
and thus is very interoperable with clients other than the one provided by DriveOnWeb themselves.

## Dropbox

Well, it's dropbox. Everyone uses it and it iss integrated in very many third party services.

Besides this:

Dropbox supports just one target folder to synchronize. On the other hand Dropbox supports Linux at the same level
as the windows clients, so I was able to work around this with symbolic links.

Dropbox seems to be able to cope with the resulting long and strange file names produced by JFileSync3 in most
situations. It seems to have troubles with certain file names I use.

Dropbox doesn't provide a WebDAV gateway but a custom API.

This product is one of the syncing options that think, it is not necessary to sync the files to mobile devices but only
to desktop devices. So mobile users might want to avoid this to protect their mobile plan, really need to have the
data in sync mobile, or are real remote users where there is not a network available in every situation (True for
countries on planet earth. Didn't test this elsewhere.)


## Google Drive

Like dropbox, Google Drive is ubiquitous.

This product is one of the syncing options that think it is not necessary to sync the files to mobile devices but only
to desktop devices. So mobile users might want to avoid this to protect their mobile plan, really need to have the
data in sync mobile, or are real remote users where there is not a network available in every situation (True for
countries on planet earth. Didn't test this elsewhere.)


## HiDrive

I never tested any of the online syncing options of HiDrive but am heavily reliying on their scp and WebDAV options.

This product is one of the syncing options that think, it is not necessary to sync the files to mobile devices but only
to desktop devices. So mobile users might want to avoid this to protect their mobile plan, really need to have the
data in sync mobile, or are real remote users where there is not a network available in every situation (True for
countries on planet earth. Didn't test this elsewhere.)


## iDriveSync

When looking for secure online storage I came accross iDriveSync. With this service you have to generate you custom
encryption passphrase and can't get your data back, if this is not provided. This gives you a hint, that they really
might be encrypting you data securely.

The passphrase is told to only be stored in you local client for local encryption and decryption.

Also the use of this feature switches off any sharing options in the service.

On the other hand, you have to provide this very passphrase to the web frontend, which has to store it in the web
session to get you data decrypted.

Since there is no Linux support available, iDriveSync didn't make it into every day use for me.


## Mega

Of course, when you need a lot of space for online storage and want to save money you come accross the mega service.

The one disadvantage using JFileSync3 together with mega is the missing WebDAV suppert (but it has a custom API).

It works fast, reliable, and provides decent status information about your synced folders.

This product is one of the syncing options that think, it is not necessary to sync the files to mobile devices but only
to desktop devices. So mobile users might want to avoid this to protect their mobile plan, really need to have the
data in sync mobile, or are real remote users where there is not a network available in every situation (True for
countries on planet earth. Didn't test this elsewhere.)


## Memopal

Memopal is a service which I just tested and never integrated into every day use.

It provides a WebDAV backend and Linux support but is in its current shape perfectly untested with JFileSync3.


## SugarSync

SugarSync used to be the most flexible service in respect to machines involved in the syncing, sharing with others,
local folder locations and so on. As a result it seemed to be too complex for many users and more recent GUIs where
over simplified.

SugarSync revealed some problems with the characters used by JFileSync3, which are now solved.

SugarSync was not really the fastest services available but very reliable.

SugarSync doesn't support WebDAV (but perhaps has a custom API).

The only reason why I stopped using it was, that they had to discontinue their free services and I would have to buy
for the services for each member of the family. Even their rebates a that time didn't fill the gap enough.

One very big advantage of SugarSync is (was?) that their mobile clients really supported syncing and not only access.
So you can really carry you file and use them offline, which is essential for real mobile users.


## Syncplicity

Once I got used to using online syncing for remote access and backup with the ubiquitous dropbox service, my dropbox
was too small very soon.

At that time I found syncplicity a very good option - and it still is.

The JFileSync3 usage has one slight disadvantage: Syncplicity has (had?) path names limited to 255 characters. JFileSync3
issues warning messages in the log when this limit is reached. Additionally JFileSync3 has an option for the encryption
to shorten encrypted file names by using more special characters to encode file names.

```
<encryption passphrase="VerySecretPassphrase" shorten="false"/>
```

Like SugarSync, Syncplicity oversimplyfied their GUIs starting with version 3. This made it impossible to freely select
a destination folder for folders shared with you.

On the other hand it works fast, reliable, and provides decent status information about your synced folders.

I'm still using Syncplicity but due to lacking Linux and WebDAV support it moved to the "B" list.

One very big advantage of SugarSync is (was?) that their mobile clients really supported syncing and not only access.
So you can really carry you file and use them offline, which is essential for real mobile users.


## TeamDrive

TeamDrive was my solution for confidential data which I didn't encrypt using JFileSync3. TeamDrive supports (supported?)
WebDAV backends so I was able to check, that the data was really encrypted like promised. This renders TeamDrive the
only service where this is possible and thus the only service I would trust.

As a result I never used TeamDrive together with JFileSync3.

TeamDrive supports Linux.

I had some trouble with automatic syncing the contents of my folders and had to regularly do this manually, which was
possible with the TeamDrive client.

## Yandex Disk

Just like dropbox Yandex Disk supports just one target folder to synchronize. On the other hand Yandex Disk supports
Linux with a command line client, so I was able to work around this with symbolic links.

Right now I'm only using their WebDAV backend, which is not very fast but accepable. Yandex Disk seems to be able
to cope with the resulting long and strange file names produced by JFileSync3.

This product is one of the syncing options that think, it is not necessary to sync the files to mobile devices but only
to desktop devices. So mobile users might want to avoid this to protect their mobile plan, really need to have the
data in sync mobile, or are real remote users where there is not a network available in every situation (True for
countries on planet earth. Didn't test this elsewhere.)

## Overview

| Service      |Linux Support |Decent Status Info|Mobile Sync|WebDAV|JFileSync3 Consideration|
|:-------------|--------------|------------------|-----------|------|-----------------------:|
| Bitcasa      | Mounting     |         -        |     -     |  -   | Problems with encrypted names |
| Box.Net      |       -      |                  |     -     |      ||
| Copy.com     | Full         |         +        |     -     |      | Problems with encrypted names |
| DriveOnWeb   |       -      |                  |     -     |  +   ||
| Dropbox      | Full         |         +        |     -     |  -   ||
| Google Drive |       -      |                  |     -     |  -   ||
| HiDrive      |       +      |                  |     -     |  +   ||
| iDriveSync   |       -      |                  |     -     |  -   ||
| Mega         | Full         |         +        |     -     |  -   ||
| Memopal      |       +      |                  |     -     |  +   ||
| SugarSync    |       -      |         +        |     +     |  -   ||
| Syncplicity  |       -      |         +        |     +     |  -   ||
| TeamDrive    | Full         |                  |           |  +   ||
| Yandex Disk  | Command Line |         -        |     -     |  +   ||
