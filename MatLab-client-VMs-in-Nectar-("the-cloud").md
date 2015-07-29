Requesting, building and managing a virtually hosted MatLab instance
--------------------------------------------------------------------

**Audience:** User

**Duration:** 20 mins typing, potentially ~20 mins wait.

**Notes:** Done once

1. Request access to MDCS USER NeCTAR project (admin to provide. Where do they request access - an email, a phone #?)

2. Login to the `NeCTAR Dashboard <https://dashboard.rc.nectar.org.au/project>`_ (this uses your UniMelb login, eg: simpsonl2/reallyhardpassword

3. Choose MDCS_users from top left drop down list called "projects".

4. User will need to create a key. Left menu, choose Access and Security.

5. Choose the second tab, "key pairs". Name the new key something. The page will download a file. For those interested this is a PGP "private" key. It will be a .pem file, you should open it in notepad or wordpad and take a look. For reference, sometimes private keys are called things like id_rsa or id_rsa.key.

6. Go to the instances in left menu

7. "Launch instance" is top right

8. Name the instance

9. From "Image Name" drop down (last option) choose **mdcs-client-template-deactivated**.

    NOTE: You can choose a Flavor if you like. Step 9 will default you to the correct size **m2.small** and exclude sizes that don't fit. If you choose any size bigger than the default, you will need to justify your decision. The space available is currently restricted, thus by choosing something larger than default will prevent others from having the same opportunity - we consider this rude. Your VM will most likely be deleted. This is your only warning.

10. Choose access and Security tab, make sure your key pair is selected

11. On the same tab select **mdcs** security group, keep **default** checked as well.

12. Availability Zone, choose Melbourne for best speeds - the MDCS is built explicitly on UMelb hardware for licensing reasons. You can leave this as default, your VM will be built where ever is free - from sunny QLD to <mumble> Tasmania.

13. After 2-5 mins you will get an IP address. Then you can ssh in and `get started <>`_.