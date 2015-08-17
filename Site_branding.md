---
title: Site branding
permalink: /Site_branding/
---

Simple Site Branding
--------------------

Let's go in a modify the login page to reflect your company's name.

First lets backup the existing login template:

` cp cats/modules/login/Login.tpl cats/modules/login/Login.tpl.bak`

Now lets open it and modify it:

` vi cats/modules/login/Login.tpl`

Find the following line:

` `<php>

<title>
CATS - Login

</title>
</php>

Let's add our company name so it shows up on the web browsers title bar:

` `<php>

<title>
SID Solutions CATS - Login

</title>
</php>

Do you have a company logo? Upload/Download it the **cats/images/** directory.

Example:

` wget `[`http://sidsolutions.net/images/logo.jpg`](http://sidsolutions.net/images/logo.jpg)

Now find the following line:

` `<php>

<div id="headerBlock">
`           `<span id="mainLogo">`C A T S`</span>
`            `<span id="subMainLogo">`Applicant Tracking System`</span>
`       `

</div>
</php>

Let's add your company's logo and link to your main site:

` `<php>

<div id="headerBlock">
`           `<span id="companyLogo"><a href="http://sidsolutions.net/"><img src="images/logojpg" border="0" alt="SID Solutions" /></a></span>
`            `<span id="mainLogo">`C A T S`</span>
`            `<span id="subMainLogo">`Applicant Tracking System`</span>
`       `

</div>
</php>

Refresh your browser and you should see something like this: