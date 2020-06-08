
# Console

## Running nerd commands:
On the training page, the buttons at the bottom, crawl / build etc. These run programs on the server, an exe you'd know it as on windows. Its built this way to get around the issue of the running of the program being tied to the browser window, it also lends itself to being automated or scheduled down the track. These programs are really best run from the command line, you get the picture of what's happening as well as seeing the raw output. Good for understanding what's going on....

Sign into the console here: https://cloud.digitalocean.com/droplets/108326391/console?no_layout=true&i=6d3b62

All commands are run on individual jobs, using it's job id. A jobs id is in the url, for example:
https://nerd.blvd.ai/jobs/242/training The job ID is 242.

Crawling only needs to be done when the external data changes (once a month).
If you do any training, you'll need to rebuild the model.
Make any mistakes cleaning/editing the data, get a new result set by running tag & result.

The command names are self explanatory.

First change to the nerd directory.

cd /var/www/nerd

console/bin/crawl -j 242
console/bin/model -j 242
console/bin/tag -j 242
console/bin/result -j 242
