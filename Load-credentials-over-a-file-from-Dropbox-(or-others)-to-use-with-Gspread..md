First get a share link from Dropbox and make sure that it ends with dl=1 instead of dl=0.

```Python
import requests

credentials = requests.get(os.environ.get('GOOGLE_JSON_KEYFILE')).json()
gc = gspread.service_account_from_dict(credentials)

```