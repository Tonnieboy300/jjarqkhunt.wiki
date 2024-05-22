## Root
### app.py
This file contains the backend code for _JJARQK_ Hunt. It uses <a href="https://flask.palletsprojects.com/">Flask</a>, a micro web framework for Python. This handles all of the requests to Hunt.
### requirements.txt
This file contains all the dependencies for `app.py`.
### README.md
This file contains short documentation for Hunt.
### .gitignore
This file lists any files that should be ignored by <a href="https://git-scm.com/">Git</a>, meaning it won't be transferred to GitHub. This mainly ensures secrets are not accidentally committed. 
### LICENSE
This file contains the license information for _JJARQK_ Hunt. Hunt is licensed under the MIT License.
## templates
This folder contains all of the HTML pages used by _JJARQK_ Hunt. These files use <a href="https://jinja.palletsprojects.com/">Jinja</a>, a template framework used by Flask. There are too many files in this directory to explain, but the most important is `base.html`. This file contains the header and footer reused on almost all pages.
## static
This folder contains all of the static files used by Hunt, such as Javascript files, CSS, and images. 
### fonts
This folder stores all the fonts used by Hunt
### icons
This folder contains versions of the _JJARQK_ logo to be used as icons on many platforms. This includes the favicon (shown in browser tabs) and icons used on mobile devices if Hunt is added to the home screen.
### scripts
This folder contains the client-side scripts served by _JJARQK_ Hunt.
## secrets
This folder stores all of the secrets used by _JJARQK_ Hunt. More information can be found in `/secrets/README.md`.
## pyscripts
This folder stores all server-side scripts used by _JJARQK_ Hunt. More information can be found in `/pyscripts/README.md`.