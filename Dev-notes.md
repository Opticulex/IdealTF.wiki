# Developer notes

These notes talk about various features and their current status and progress including info on future updates and what to expect.

## Logins

The login system was completely removed in v2.1.5 and later after many conflicts, problems and major issues with the code causing delays in releases and inflating hours between releases by double. Logins took a long time, often encountered errors and were very insecure and impractical. 

The entire system has been scrapped for now buy a better login system might come in the future when cloud-hosted bot environments (the equivalent of Premium accounts) are reimplemented.

## Autoupdater

The bot already comes with an auto updater, but this is just used to execute very small changes done in a Batch script, such as fixing missing temp directories or setting the Ip address of the login server (old). This is also going to be used to notify the program if a large, versioned update is available.

When a new version is rolled out, you will get an update prompt telling you to update and given the options to either Upgrade now, get reminded later or visit the release on GitHub. This system is complete as of v2.1.6 but more work needs to be done to make it more reliable. This feature should come in a release fairly soon.