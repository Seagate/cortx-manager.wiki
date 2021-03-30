# For Developement Setup:
* Add following json snippet to csm configuration template.
```Json
"DEPLOYMENT": {
    "mode": "dev"
  },
```
* Replace `TMPL_CSM_SECRET_KEY` with same as that of `TMPL_CSM_USER_KEY`.
* Replace `TMPL_SGIAM_SECRET_KEY` with same as that of `TMPL_SGIAM_USER_KEY`.
* Your sample template will look like:
```Json
"DEPLOYMENT": {
    "mode": "dev"
  },
  "cortx": {
    "software": {
      "csm": {
        "user": "csm",
        "secret": "csm"
      },
      "openldap": {
        "sgiam": {
          "user": "sgiamadmin",
          "secret": "ldapadmin"
        }
      }
    }
  },
```
