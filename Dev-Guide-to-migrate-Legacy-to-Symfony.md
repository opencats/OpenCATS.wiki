# Introduction

# Decisions
In order to simplify deployment and installation, the default mode for running OpenCATS will be docker (on all platform). 

# Migration challenges
90% of the time is spent on updating test code. 
What's causing the issue? Mainly selenium and the PHP frameworks being used do not play well nor work reliable with:
* code that's using blocking javascript alert and confirm functions
* code that's using iframes

# How Legacy OpenCATS and Symfony OpenCATS work together?

# How to migrate code from legacy folders to OpenCATS



