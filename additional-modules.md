## addons: print pdf
On RedHat 7.0:

	sudo yum install -y xorg-x11-fonts-75dpi
	sudo yum install -y xorg-x11-fonts-Type1

Download rpm, e.g.
	wget https://bitbucket.org/wkhtmltopdf/wkhtmltopdf/downloads/wkhtmltox-0.13.0-alpha-7b36694_linux-centos7-amd64.rpm


## enable docx import
Import footnotes and table of contents with pandoc (pandoc should be installed) using pypandoc
Import [Core properties](http://python-docx.readthedocs.io/en/latest/dev/analysis/features/coreprops.html)

<!-- ## enable zotero import -->

## test

Run django test, using a test databse:

		python manage.py test


Without using a database backend, e.g. to test Zotero connection:

		python manage.py test miller.test.zotero.ZoteroTest --testrunner=miller.test.NoDbTestRunner
