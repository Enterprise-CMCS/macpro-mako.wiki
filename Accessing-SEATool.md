# Setting up account

1. Reach out to Brian and he will get you access
2. On chrome the SEATool website registers as the same as your EUA for the password manager.

**⚠️ DO NOT SAVE PASSWORD ON CHROME ⚠️**

It will overwrite your EUA password and then you might get locked out of your EUA account.

## Resetting password

**⚠️ PLEASE DON'T LOSE YOUR PASSWORD ⚠️**

You will have to reach out to Brian again to reset your password, as the “reset Password” link does not work.

# SEATool Dev vs. SEATool Val

As you might guess, SEATool Dev is the dev environment for SEATool and the data there is what is used for feature branches as well as `mako-dev`. Similarly SEATool Val is the val environment and that is the data used with `mako-val`. Likely you will only get access to SEATool Dev: https://seadev.cms.gov/, but if you have VAL access beware emails will be sent out to real CMS users so proceed with caution. 

# Viewing a Package

Once you are able to log into SEATool you can search and create a new package. Let’s go through the process of viewing a package:

1. When you login you will be directed to the home tab, so navigate to SEA Add/Edit
<img width="700" alt="Add/Edit" src="https://github.com/user-attachments/assets/dea767e6-d675-4c93-b2e4-fca8510abdaf" />

2. You may search with any of the parameters, although most likely you will use the package id like I have here:
<img width="700" alt="Searching for package" src="https://github.com/user-attachments/assets/1f239f8e-1c80-4c38-929a-c04b8ba9a7ca" />

3. To view click on the magnifying glass, to edit click on the pencil and paper and it’s that easy!
<img width="700" alt="View and Edit Package" src="https://github.com/user-attachments/assets/82e8ca85-3794-4041-b86d-f3089d27f016" />

**WARNING:** when editing, if you click on a field you don’t need and trigger the form validation there is no way to clear it without restarting the form. So proceed with patience. 

# Creating a New Package

## Review of the Process

Before we get started remember the usual process is `create new package in OneMAC` → `create new package in SEATool` The other way around is a NOSO. 

I made this simplified drawing of the correct order of package creation:  

<img width="500" alt="Package Flow" src="https://github.com/user-attachments/assets/e57f3367-243e-41d2-99b3-fbc4efc4fb08" />

## Steps to Create New Package

1. So if you are working through the normal workflow, create your package on OneMAC first. (NOSO work skip this step)

2. Navigate to SEATool of your environment, and click on SEA add/Edit just as you did above. 

3. Then scroll to the bottom and click: “Add New” 
<img width="700" alt="Add New Package On SEATOOL" src="https://github.com/user-attachments/assets/d8c4aa31-1979-4f56-ad68-83cbb4ffb565" />

4. Fill out the first 4 input boxes with matching information that you have on the OneMAC system. Here is an example:    
<img width="700" alt="First Step of New Package" src="https://github.com/user-attachments/assets/347f38a5-ada0-46aa-9dc8-f15299318779" />

Then Click “Confirm, Save, and Proceed to Next Step”

5. It is hard to tell which fields are required, so a quick trick is to scroll to the bottom and hit save and everything that turns red is what you need to fill out. 

*NOTE:* If you are on val use `Brian Francis` or `Padma Boggarapu` as CPOC so a CMS user won’t get the tests emails.

6. Once you are good to go, you can save and you should be all set.

7. Go back over to OneMAC and verify your package was updated.