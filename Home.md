# Welcome to the AiPrompt wiki!

AiPrompt - A Midjourney companion.

## Overview

AiPrompt is just a tool built with a single scope, facilitating the copy-paste-edit madness that comes with "bulk" stuff.

## Why

We needed to generate a lot of images with the same setup.

## How

Midjourney's prompt are built in a very specific way, when you have to work on different subjects you will find yourself in a situation in which you basically copy/paste/edit things, many times, too many times.

# Example

You have this prompt:
_"high quality sticker logo of a monkey, vibrant illustration, stencil, flat white background"_
you think it works fine, then you need a cheetah, a squirrel... so far so on.


_Here comes the companion_

![Screenshot of the application running](https://github.com/Solexma/aiprompt/assets/1021567/a5099a85-81f2-4d29-b19d-1a5f6040c9d1)


## Explain
* **Prefix**: _high quality sticker logo of_
* **Subject**: _a monkey_
* **Suffix**: _vibrant illustration, stencil, flat white background_

subjects input supports multiline, so you can prepare a list.

_(a comma between the subjects and the suffix will be added by design)_

## Also

* **Settings**: Prefix and Suffix are the settings and you can save them
* **List**: You can save also the subjects list

## Source code:
### Install:
`pip install -r requirements.txt`

### Run:
`python main.py`

## Binary:
Working in progress.