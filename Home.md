Welcome to the documentation for _JJARQK_ Hunt! Check out the sidebar for pages going further into depth into the use of Hunt.
## Basic Usage
### Hunting
Hunting is the flagship feature of _JJARQK_ Hunt, providing users with restaurants in their area. In depth information can be found at <a href="https://github.com/Tonnieboy300/jjarqkhunt/wiki/Hunt">Hunt</a><br>

Upon opening _JJARQK_ Hunt to `/`, you should see the Hunt home screen (example below)

<img width="1512" alt="Screenshot 2024-05-23 at 1 58 33 PM" src="https://github.com/Tonnieboy300/jjarqkhunt/assets/112512720/ce00162d-709e-401f-8511-a2bcd40779af" >

Fill out the text boxes:
* Location: Address or coordinates to search around. Press "Current Location" to use coordinates provided by your device.
* Range: The radius, in miles, to search.
* Tags (Optional): Categories, in a comma separated list, to search.

Once you have filled out the text boxes, press submit. <br>
This opens the `/search` url with the information you inputted. The Hunt servers use this information to search the database of restaurants that meet your criteria. An example of the `/search` page can be seen below.

<img width="1512" alt="Screenshot 2024-05-23 at 2 18 31 PM" src="https://github.com/Tonnieboy300/jjarqkhunt/assets/112512720/5c1bb1c6-9b05-49f2-aeac-ce533af63f63">

Each listed location has a few pieces of data:

* Name: The name of the restaurant
* Description: A short 1 or 2 sentence description of the restaurant
* Address: The location of the restaurant
* Website: A website providing further information about the restaurant
* Tags: Categories that the restaurant fits into
### Submitting Restaurants
At the bottom of all pages is a "Submit a Restaurant" link, which links to the `/submit` page (shown below)

<img width="1512" alt="Screenshot 2024-05-23 at 2 28 59 PM" src="https://github.com/Tonnieboy300/jjarqkhunt/assets/112512720/8dbd7dae-1b2d-43f1-85ec-1f4379378248">

To submit a restaurant, fill out all of the text boxes:

* Name
* Description
* Address
* Tags
* Website

Then press submit. 
### Handling Submissions
Hunt includes a web interface for handling submissions. More information can be found at <a href="https://github.com/Tonnieboy300/jjarqkhunt/wiki/Submissions">submissions</a>.
#### Creating Admin Accounts
Admin accounts can be created at `/admin/newuser`. Simply input a username and password then submit. This returns a JSON file, which is added to a database of accounts.

<img width="1512" alt="Screenshot 2024-05-23 at 2 47 52 PM" src="https://github.com/Tonnieboy300/jjarqkhunt/assets/112512720/5418a9c9-77c8-499f-a9c6-23afe231946c">

#### Login and Judging Submissions
At `/admin`, you can login to Hunt using an account added to the `auth` collection. By inputting a valid username and password, a session ID cookie is placed onto your computer to authenticate you.

<img width="1512" alt="Screenshot 2024-05-23 at 2 49 49 PM" src="https://github.com/Tonnieboy300/jjarqkhunt/assets/112512720/9edeb65b-24ce-4437-bfd8-fdd9002e52f0">

Once a valid session ID is detected, you are redirected to `/admin/submissions`, which allows you to judge submissions.

<img width="1511" alt="Screenshot 2024-05-23 at 2 52 31 PM" src="https://github.com/Tonnieboy300/jjarqkhunt/assets/112512720/56c1074b-c42c-40f3-94af-1a4006b3c6da">

This page lists all current submissions and their data, including:
* Name
* Description
* Address
* Tags
* Website

Below this is an approve and deny button. While both of these buttons remove the submission from the `submission` collection, "approve" first transfers the submission's data to the `restaurants` collection.

### Misc. Pages
_JJARQK_ Hunt includes two static information pages, `/about` and `/legal`, which are both linked at the footer of each page. `/about` provides a short overview of _JJARQK_ and Hunt's creation. `/legal` contains the _JJARQK_ Hunt terms of service.

## How Hunt Works
_JJARQK_ Hunt uses Flask, a web framework for creating websites with Python. It contacts a MongoDB Atlas database, which is maintained by MongoDB. It uses several third party libraries, which can be found <a href="https://github.com/Tonnieboy300/jjarqkhunt/network/dependencies">here</a>.