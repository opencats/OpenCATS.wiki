---
title: Joomla module
permalink: /Joomla_module/
---

This Joomla Module is currently deprecated as it was available only on Joomla 1.5.x it shoudl be updatable but I no longer run Joomla so have moved to the (far simpler!) Wordpress plugin instead. 

The Joomla Module for Joomla 1.5.x
`     - replaces the 'careers portal' entirely`
`     - pulls data directly from the CATS MySQL db (it respects the 'public' checkbox when deciding whether to display or hide vacancies')`
`     - it supports candidate questionnaires`
`     - supports categorisation of jobs, with different job listings per category.`
`     - applicants are entered directly into CATS backend databases, as if applicant was using the CATS career portal.`

**This version currently considered to be version 0.1**

Automated Installation
----------------------

If you want to test the Joomla module, the simplest way is to run the joomlapack installer. To do this, download the archive file from the opencats download directory - <http://www.opencats.org/downloads/site-www.chasejobs.co.uk-20081031-103400.zip> and install it as if it were a brand new Joomla installation;

-   unzip the archive file locally to your workstation
-   upload the files to your site (please rename the .htaccess file in the root directory to htaccess.txt temporarily)
-   run the Joomla installaiton by pointing your browser to <http://www.example.com/installation/index.php>

**Once installed, the Joomla homepage for your site WILL NOT display!**

you will need to edit helper.php in /your_path/modules/mod_catsone to have a valid MySQL username and password for your own cats installation.

Currently this installation has been tested and works reliably.

**Note that this will install Joomla 1.5.2 with associated known security holes**

Once installed, you are advised to immediately run the patch from Joomla 1.5.2 to the most recent 1.5.x release 