Two methods;

the Sphinx package from the original CATS files, and manually using the
latest Sphinx

Using the Sphinx package
------------------------

Download the Sphinx package and untar in a local directory on your cats
server;

`wget `[`http://www.opencats.org/downloads/sphinx_for_cats.tar.gz`][]\
`tar -xvf sphinx_for_cats.tar.gz`

run the script (as a normal user)

`chmod 755 install.sh `\
`./install.sh`

Manually using the latest Sphinx
--------------------------------

Install and Configure Sphinx by mabdalla » Fri Jul 02, 2010 3:18 am

These instructions apply to a SUSE Linux installation of CATS where the
CATS package has been installed in the directory /srv/www/htdocs/cats.
If your installation differs, you will need to make appropriate
adjustments to the paths referenced in this documentation.

### Basic Requirements

-   Installed and operational CATS system
-   functional cron
-   LSB compatible init.d for run control

### What it Does

The Sphinx package consists of two primary parts, the indexer that
creates the search indexes and is run periodically to rebuild those
indexes, and the searchd daemon that handles the queries from the
sphinxapi.php library.

The CATS integration design calls for a primary index, cats, that is
rebuilt once per day via cron.daily. This once per day rebuild picks up
all candidates/resumes in the database and completely reindexes the text
resume, key skills, and candidate’s first and last names. Additionally,
it resets the sph\_counter to a high water mark.

A second delta index, catsdelta, handles additions to the database
during the business day via a cron script that rebuilds only the
secondary delta index based on the high water mark set at the prior run
of the primary index. It is evisioned that this script would run every
20 or 30 minutes during the business day to keep that delta index up to
date with recent additions to the database.

### Installation Instructions

- Download the Sphinx tarball <http://sphinxsearch.com/downloads.html> -
Configure, make, and make install the tarball according to the
installation documentation <http://sphinxsearch.com/doc.html#installing>
at the sphinxsearch.com <http://sphinxsearch.com/> site. On the SUSE
box, this installed Sphinx in the following directories;

`/usr/local/bin/indexer`\
`/usr/local/bin/searchd`\
`/usr/local/man/man8/searchd.8.gz`\
`/usr/local/etc/sphinx.conf.dist`\
`/usr/share/doc/packages/sphinx-0.9.7-rc2`\
`/usr/share/doc/packages/sphinx-0.9.7-rc2/COPYING`\
`/usr/share/doc/packages/sphinx-0.9.7-rc2/doc`\
`/usr/share/doc/packages/sphinx-0.9.7-rc2/doc/mk.cmd`\
`/usr/share/doc/packages/sphinx-0.9.7-rc2/doc/sphinx.css`\
`/usr/share/doc/packages/sphinx-0.9.7-rc2/doc/sphinx.html`\
`/usr/share/doc/packages/sphinx-0.9.7-rc2/doc/sphinx.txt`\
`/usr/share/doc/packages/sphinx-0.9.7-rc2/doc/sphinx.xml`\
`/usr/share/doc/packages/sphinx-0.9.7-rc2/INSTALL`

Copy sphinxapi.php

- Copy the api/sphinxapi.php file to
/srv/www/htdocs/cats/lib/sphinxapi.php

Create Indexer Cron Script

- Create the following cron script in /etc/cron.daily/

  [`http://www.opencats.org/downloads/sphinx_for_cats.tar.gz`]: http://www.opencats.org/downloads/sphinx_for_cats.tar.gz
