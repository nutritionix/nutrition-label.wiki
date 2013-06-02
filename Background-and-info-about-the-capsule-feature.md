<b>from leejay</b>

Hi Matt and Vince,

I just realized that one big feature (or I assume it's a big feature) of Nix that I have no idea on how it works.

I am not sure if I will be working on this if there is a need or the new programmer but either way, we need some info on this especially on how to test this as this can only be run on the live site.

Are there special setup we need to do to test this locally?

Thanks.

***

<b>from vince</b>

Hi Leo,

the code is simple look under /mainsite/modules/enterprise/controllers/CapsuleController.php
Basically we have a temp table where all the capsule companies are stored and matched against companies that we store in the locations table.
New companies are created if a capsule company doesn't exist in the Locations table.
For the https error just check the Locations model to make sure the validation rule for the website field is working correctly. Currently there is no way to test locally unless we set up a test capsule crm and use that for testing.

***

<b>from leejay</b>

Hi Vince,

Can you help give me instructions on how to setup a capsule CRM?

I am not planning on installing one yet but we might need to instead of doing the test on the live site when we need to make a change on the capsule module.

Thanks

***

<b>from vince</b>

Im not sure how to do that. Matt may know that.

***

<b>from matt</b>

Leo - if you go to http://capsulecrm.com/signup you can set up a free account and API key and use it for sandbox testing purposes.

Here is their API: http://developer.capsulecrm.com/

***

<b>from leejay</b>

Hi Matt,

Thanks for this info.

I will create a mantis sticky task and add this conversation so Rolan or I can use this info as reference if we need to change the Nix capsule code.

Thanks