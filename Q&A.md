## What is Canvass?

Canvass is statistic generation and compilation application that may be used to gather many types of data, from hardware information to timezone and `yum` packages. Canvass is currently a work in progress; nothing is set in stone, and not many things are finalized. Canvass will compile its gathered data and create graphs,  maps, charts, and tables, depending on the data's intended use. This will range from helping Kernel developers to Fedora website maintainers, individual WGs, and many more. 

## What can Canvass do?

Canvass can currently gather hardware, general location, and time zone information. 
Canvass plots charts and maps with the gathered information through a Flask application.

## What will Canvass do?

This is still to be determined. Canvass may collect all sorts of data, as part of an opt-in process. 
Users' privacy is important, and we do not want to collect statistics when it is unwanted. The initial statistic gathering will occur during installation, as an Anaconda hook or D-Bus hook. Sending the data will require an Internet connection.

## How will Canvass work?

The Canvass server will expose an API endpoint to be contacted by clients. There will need to be an anti-botting mechanism using nonces or large certificate key sizes to help prevent botting.

## Why should we collect statistics?

Statistics can help us in many ways. Currently, hypothetical usecases are listed below:

 - Find out the % of people still using 32-bit processors. Determine whether the hidden 32-bit download button should be bigger.
 - Find the most popular `yum` packages to help suggest trending applications.
 - Gather network chip information to identify hardware that may not be completely compatible with the Linux kernel.
 - View interesting graphs to learn more about Fedora's userbase. 